# ch5-T1L3 软件架构总览

本文描述 `tg-rcore-tutorial-ch5-T1L3` 作为独立 crate 的实现结构、执行路径与模块分工。

## 1. 系统定位

`ch5-T1L3` 是运行在 RISC-V S 态的 `no_std` 裸机内核样例，在 ch4 地址空间基础上进一步引入“完整进程管理语义”。

本 crate 的关键能力：

- 基于 PCB 的进程生命周期管理；
- `fork/exec/wait/exit/getpid` 进程语义闭环；
- `spawn` 直接创建子进程（不复制父进程地址空间）；
- 带优先级的 stride 调度；
- ch4 内存接口迁移（`mmap/munmap/sbrk`）并与进程结构对接。

与 ch3/ch4 的核心差异：

- ch3 聚焦多任务轮转；
- ch4 聚焦地址空间隔离；
- ch5 聚焦“进程关系 + 创建替换回收 + 调度策略”。

---

## 2. 目录与模块职责

```text
tg-rcore-tutorial-ch5-T1L3/
├── .cargo/config.toml         # 默认目标、QEMU runner、tg-user 配置
├── build.rs                   # 生成 linker.ld，构建用户程序并嵌入 APP_ASM
├── Cargo.toml                 # crate 元信息、features 与依赖
├── README.md                  # 章节说明文档
├── exercise.md                # 练习要求（spawn + stride + mmap/munmap 迁移）
└── src/
    ├── main.rs                # 启动、内核空间、trap/syscall 分发、接口实现
    ├── process.rs             # Process 定义（fork/exec/from_elf/sbrk/priority）
    └── processor.rs           # 全局 PROCESSOR 与 ProcManager 调度管理
```

---

## 3. 分层架构

```text
用户程序（shell/initproc + app ecall）
      │
      ▼
syscall 语义层（main.rs::impls）
      │
      ▼
进程对象层（process.rs::Process）
      │
      ▼
进程管理与调度层（processor.rs::ProcManager + tg-task-manage::PManager）
      │
      ▼
地址空间/上下文层（tg-kernel-vm + tg-kernel-context::foreign）
      │
      ▼
RISC-V Sv39 + QEMU virt
```

### 3.1 `main.rs`：系统编排与执行主循环

主要职责：

1. 初始化内核堆、内核地址空间、传送门与 syscall 框架；
2. 通过 `initproc` 启动第一个用户进程；
3. 在主循环中从 `PROCESSOR` 拉取就绪进程执行；
4. 处理 `ecall` 并将结果映射为进程状态迁移：
   - `EXIT` -> `make_current_exited`；
   - 其他 syscall -> `make_current_suspend`；
   - 异常 -> 杀死当前进程。

### 3.2 `process.rs`：进程抽象与地址空间操作

`Process` 是 ch5 的核心对象，封装：

- `pid`；
- `ForeignContext`（含 `satp`）；
- 独立 `AddressSpace`；
- 堆管理状态（`heap_bottom/program_brk`）；
- stride 调度字段（`stride/priority`）。

关键方法：

- `from_elf`：构建全新进程；
- `fork`：深拷贝父进程地址空间生成子进程；
- `exec`：保留 PID，替换程序映像与上下文；
- `set_priority/pass/advance_stride`：服务 stride 调度；
- `change_program_brk`：实现 `sbrk`。

### 3.3 `processor.rs`：进程管理与调度实现

- `Processor`：全局 `PManager<Process, ProcManager>` 包装；
- `ProcManager`：
  - `tasks: BTreeMap<ProcId, Process>` 保存实体；
  - `ready_queue: VecDeque<ProcId>` 保存可运行队列；
  - `fetch()` 扫描最小 stride 进程，并在选中后 `advance_stride()`。

---

## 4. 运行时关键路径

### 4.1 启动阶段

1. `_start` 设栈进入 `rust_main`；
2. 初始化内核空间并激活 Sv39；
3. 初始化 `PROCESSOR` 管理器；
4. 从 `APPS` 取出 `initproc` 构造第一个进程并入队。

### 4.2 调度阶段

1. `find_next()` 选择可运行进程；
2. 通过 `MultislotPortal` 切换到用户态执行；
3. trap 回到内核后分发 syscall；
4. 根据返回结果更新进程状态并继续下一轮。

### 4.3 进程关系阶段

- `fork` 创建子进程并绑定父 PID；
- `wait` 回收子进程退出码；
- `spawn` 直接创建执行目标程序的新子进程；
- `exec` 用新 ELF 替换当前进程镜像。

---

## 5. 系统调用分工（ch5 视角）

- IO：`read/write`（含地址翻译与权限校验）；
- Process：`exit/fork/exec/wait/getpid/spawn/sbrk`；
- Scheduling：`sched_yield/set_priority`；
- Clock：`clock_gettime`；
- Memory：`mmap/munmap`（迁移自 ch4 模型并对接当前进程）。

---

## 6. 配置与外部依赖

主要依赖：

- `tg-task-manage`：进程关系与状态机管理；
- `tg-kernel-vm`：页表与地址空间抽象；
- `tg-kernel-context`：跨地址空间上下文执行；
- `tg-syscall`：syscall 分发框架；
- `tg-linker`：内核/应用链接与元数据。

---

## 7. 当前实现边界

当前实现保持教程最小可运行目标，暂不覆盖：

- 信号机制与复杂进程控制；
- 多核并发调度；
- 完整终端作业控制；
- 高级公平性与负载均衡策略。

但已形成“进程创建-替换-等待-回收 + 优先级调度”的完整教学闭环。