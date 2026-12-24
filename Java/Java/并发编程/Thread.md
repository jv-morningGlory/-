# Java 线程状态（`Thread.State`）

## 1. 六种状态总览

| 状态 | 含义 | 常见场景 |
| --- | --- | --- |
| `NEW` | 已创建，尚未启动 | 创建 `Thread` 后、调用 `start()` 前 |
| `RUNNABLE` | 正在执行或可被调度执行 | 调用 `start()` 后参与调度 |
| `BLOCKED` | 等待获取监视器锁 | 进入 `synchronized` 时锁被占用 |
| `WAITING` | 无超时地等待其他线程的动作 | `wait()`、`join()`、`LockSupport.park()` |
| `TIMED_WAITING` | 带超时地等待 | `sleep(ms)`、`wait(ms)`（`ms > 0`） |
| `TERMINATED` | 线程已结束 | `run()` 执行完毕或因未捕获异常退出 |

## 2. `WAITING` 与 `BLOCKED`

| 对比项 | `WAITING` | `BLOCKED` |
| --- | --- | --- |
| 在等什么 | 通知、目标线程结束或其他唤醒条件 | 获取 `synchronized` 使用的监视器锁 |
| 典型场景 | 调用 `obj.wait()` 后等待通知 | 尝试进入 `synchronized (obj)` 时，`obj` 的锁被占用 |

> **`wait()` 被通知后**，线程必须重新取得同一对象的监视器锁，才能从 `wait()` 返回。等待重新获取锁时，线程处于 `BLOCKED` 状态。

## 3. 守护线程与非守护线程

守护线程通常在后台为应用提供服务。两者的区别体现在 **JVM 何时开始关闭**。

| 线程类型 | 对 JVM 退出的影响 |
| --- | --- |
| 守护线程 | 即使仍在运行，也不会阻止 JVM 开始关闭 |
| 非守护线程（用户线程） | 只要还有已启动的非守护线程存活，JVM 就不会因线程运行完毕而开始关闭 |

## 4. 常用方法速查

### 启动与调度

| 方法 | 作用与状态 | 释放监视器锁 |
| --- | --- | --- |
| `start()` | 启动新线程，`NEW` → `RUNNABLE` | — |
| `run()` | 直接调用时由当前线程执行，不会启动新线程 | — |
| `Thread.yield()` | 提示调度器让出当前处理器，线程保持 `RUNNABLE` | 否 |
| `Thread.sleep(ms)` | 当前线程休眠，通常为 `TIMED_WAITING` → `RUNNABLE` | 否 |

### 等待与唤醒

| 方法 | 作用与状态 | 释放监视器锁 |
| --- | --- | --- |
| `join()` | 等待目标线程结束。目标线程仍存活时，调用者通常进入 `WAITING` | 不释放调用者持有的业务锁 |
| `obj.wait()` | 等待通知，调用者进入 `WAITING` | 释放 `obj` 的锁 |
| `obj.wait(ms)` | 带超时地等待通知。`ms > 0` 时，调用者进入 `TIMED_WAITING` | 释放 `obj` 的锁 |
| `obj.notify()` / `obj.notifyAll()` | 通知一个或全部在 `obj` 上等待的线程。被通知线程须重新获取锁 | 否 |
| `LockSupport.park()` | 挂起当前线程。若实际发生等待，则进入 `WAITING` | 否 |
| `LockSupport.unpark(t)` | 使 `t` 的许可可用。若 `t` 正在 `park()` 中等待，则可恢复运行 | — |

> 调用 `wait()`、`notify()` 或 `notifyAll()` 前，当前线程必须持有对应对象的监视器锁。

### 中断

| 方法 | 作用 |
| --- | --- |
| `interrupt()` | 请求中断，具体表现取决于目标线程正在执行的操作 |
| `isInterrupted()` | 查询目标线程的中断标志，保留标志 |
| `Thread.interrupted()` | 查询并**清除**当前线程的中断标志 |

参考：[Thread.State](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.State.html) · [Thread](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html) · [Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html) · [LockSupport](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/LockSupport.html)
