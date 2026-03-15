# ch5-T1L3 Exercise 实现报告（spawn / stride / mmap&munmap 迁移）

本文对应 `exercise.md` 要求，说明当前 `tg-rcore-tutorial-ch5-T1L3` 是如何完成 chapter5 练习功能的。

## 1. 练习目标

chapter5 练习包含三项主线：

1. 迁移上一章 `mmap/munmap` 到新的进程管理结构；
2. 实现 `spawn` 系统调用（ID 400）；
3. 实现 stride 调度，并提供 `set_priority`（ID 140）。

同时约束：ch5 需要前向兼容此前章节的多数测例（除 trace 相关）。

---

## 2. 代码落点

- `src/main.rs`
  - `impl Process for SyscallContext`：`spawn` 与其他进程 syscall；
  - `impl Scheduling for SyscallContext`：`set_priority`；
  - `impl Memory for SyscallContext`：`mmap/munmap`。
- `src/process.rs`
  - 新增 stride/priority 字段与方法；
  - `fork/exec/from_elf` 保持进程语义。
- `src/processor.rs`
  - `ProcManager::fetch` 按最小 stride 选进程并推进 stride。

---

## 3. spawn 系统调用实现

## 3.1 语义目标

`spawn(path, count)` 直接创建一个执行目标程序的新子进程：

- 成功返回子进程 PID；
- 失败返回 `-1`；
- 不要求复制父进程地址空间。

## 3.2 实现流程

在 `main.rs` 的 `impl Process for SyscallContext` 中：

1. 通过当前进程地址空间把 `path` 翻译为可读字符串；
2. 在 `APPS` 查找同名程序并解析 ELF；
3. 使用 `Process::from_elf(elf)` 创建新进程；
4. 用当前进程 PID 作为父进程关系，调用 `PManager::add` 入管理器；
5. 返回新 PID。

若路径无效、找不到程序或 ELF 解析失败，返回 `-1`。

---

## 4. stride 调度实现

## 4.1 进程字段设计

`process.rs` 中每个进程新增：

- `stride: usize`（初始 0）；
- `priority: usize`（初始 16）。

并提供：

- `set_priority(prio)`：`prio < 2` 返回 `-1`；
- `pass()`：`BIG_STRIDE / priority`；
- `advance_stride()`：被调度后累加 stride。

## 4.2 调度器改造

`processor.rs` 的 `fetch()` 不再简单 FIFO，而是：

1. 扫描 `ready_queue` 中所有 runnable 进程；
2. 选择 stride 最小者；若并列则 PID 更小者优先；
3. 取出该进程并调用 `advance_stride()`；
4. 返回其 PID 供运行。

## 4.3 set_priority 系统调用

在 `main.rs` 的 `impl Scheduling` 中：

- `set_priority` 直接委托 `current.set_priority(prio)`；
- 与调度器的 `pass` 计算联动，控制后续时间份额。

---

## 5. mmap/munmap 迁移

## 5.1 迁移重点

从 ch4 的“按进程地址空间操作”迁移到 ch5 的“当前运行进程（`PROCESSOR.current()`）地址空间操作”。

## 5.2 mmap 逻辑

- 校验 `addr` 页对齐；
- 校验 `prot` 仅低三位且非 0；
- 校验 `addr + len` 不溢出；
- 校验与现有映射 `areas` 不重叠；
- 根据 `prot` 映射到 `VmFlags` 并建立匿名映射。

## 5.3 munmap 逻辑

- 校验 `addr` 页对齐；
- 校验范围不溢出；
- 逐页确认目标区间已被映射；
- 调用 `unmap(range)` 解除映射。

以上语义与 chapter4 保持一致，但调用上下文切换为 ch5 的进程调度框架。

---

## 6. 兼容性说明

- chapter5 从 syscall 层移除了 trace 维护要求（按题目说明）；
- 其余 syscall（含 memory）继续可用，以满足前向兼容测例；
- 进程生命周期由 `PManager` 统一管理，`wait` 负责回收退出子进程。

---

## 7. 验证方式

在 `tg-rcore-tutorial-ch5-T1L3` 目录执行：

```bash
cargo run --features exercise
```

按题目要求在终端输入：

```text
tg-rcore-tutorial-ch5_usertest
```

或直接运行：

```bash
./test.sh exercise
```

重点检查：

- `spawn` 能创建并运行指定程序；
- `set_priority` 合法/非法输入返回值正确；
- stride 调度体现优先级差异；
- `mmap/munmap` 参数与映射校验符合预期。

---

## 8. 已知边界

当前实现以教学最小闭环为目标：

- 调度选取采用线性扫描（可读性优先）；
- 未实现更复杂的公平性修正与统计；
- 内存错误恢复策略保持简化。

这与 chapter5 实验要求一致，并保留后续扩展空间。