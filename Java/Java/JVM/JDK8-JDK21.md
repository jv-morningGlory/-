# JDK 8 到 JDK 21 的关键变化

| 版本 | 特性 | 用途 |
| --- | --- | --- |
| JDK 8 | 传统的 JDK / JRE 目录结构 | 理解开发工具、运行环境与 JVM 的关系 |
| JDK 9 | JPMS、`jlink` | 管理模块依赖，按需构建运行时镜像 |
| JDK 10 | 局部变量类型推断 `var` | 省去局部变量声明中容易推断的类型 |
| JDK 11 | 标准 HTTP Client | 在 Java 应用中发送 HTTP 请求 |
| JDK 15 | 文本块 | 编写多行 SQL、JSON 或 HTML |
| JDK 16 | `record` | 定义 DTO、查询结果等数据载体 |
| JDK 17 | 密封类和密封接口 | 限定类型的直接子类型 |
| JDK 21 | 虚拟线程 | 提高大量阻塞 I/O 任务的并发吞吐量 |

## JDK 8 · JDK、JRE 与 JVM

以 Oracle JDK 8 为例，**JDK** 提供 `javac` 等开发工具，并包含 `jre/` 目录。**JRE** 提供运行 Java 程序所需的 **JVM** 和类库。JVM 负责加载类和执行字节码。[JDK 8 目录结构](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/jdkfiles.html)

## JDK 9 · 模块系统与定制运行时

### Java 平台模块系统（JPMS）

JDK 9 将 JDK 拆分为具名模块，例如提供核心类库的 `java.base` 和提供 JDBC API 的 `java.sql`。应用也可以通过 `module-info.java` 声明模块，用 `requires` 指定依赖，用 `exports` 声明对外开放的包。已有应用可以继续通过类路径运行，按需采用模块化。[JDK 9 发布说明](https://docs.oracle.com/javase/9/whatsnew/toc.htm)

### `jlink` 与 `jdeps`

`jlink` 将指定模块及其传递依赖链接为一个**运行时镜像目录**。镜像自带 Java 启动器和 JVM。模块化应用可以连同自身模块一起打包，普通 JAR 则可以随镜像单独分发，再用镜像中的 `java -jar` 启动。[Oracle `jlink` 文档](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jlink.html)

以下命令在 Windows 上生成一个只包含 `java.base` 的运行时镜像，并查看其中的模块。

```powershell
jlink --add-modules java.base --output runtime
.\runtime\bin\java.exe --list-modules
```

- **平台兼容性**。镜像中的 JVM 和原生库与目标操作系统及 CPU 架构绑定，部署时需要为不同目标平台提供对应的镜像。
- **静态分析的局限**。`jdeps` 可以分析字节码中的依赖。通过 `Class.forName()` 按配置加载的类、`ServiceLoader` 在运行时选中的实现，以及 Spring 自动配置触发的运行时依赖，都可能超出静态分析的覆盖范围。对通过 JPMS 声明的服务，可以用 `jlink --bind-services` 链接匹配的提供者模块。镜像构建后应验证实际用到的功能。[Oracle `jdeps` 文档](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jdeps.html) · [Oracle JDK 迁移指南](https://docs.oracle.com/en/java/javase/21/migrate/preparing-migration.html)

## JDK 10 · 局部变量类型推断

`var` 由编译器根据初始化表达式推断类型。比如 `var name = "Java";` 中，`name` 的静态类型是 `String`，后续赋值仍须符合该类型。`var` 适合类型从上下文容易看出的局部变量。[Java 语言变更记录](https://docs.oracle.com/en/java/javase/21/language/java-language-changes-release.html)

## JDK 11 · 标准 HTTP Client

`java.net.http.HttpClient` 在 JDK 11 成为标准 API，支持 HTTP/1.1 和 HTTP/2。`send()` 同步发送请求，`sendAsync()` 异步发送并返回 `CompletableFuture`。应用可以用它调用外部 HTTP 接口。[JDK 11 `HttpClient` API](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html)

IntelliJ IDEA 的 `.http` 文件用于在编辑器里手动发送请求和调试接口。[IntelliJ IDEA HTTP Client 文档](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html)

## JDK 15 · 文本块

文本块以 `"""` 开始和结束，可直接写多行字符串，减少引号转义和字符串拼接。[Java 语言变更记录](https://docs.oracle.com/en/java/javase/21/language/java-language-changes-release.html)

```java
String json = """
        {
          "status": "ok"
        }
        """;
```

## JDK 16 · Record

`record` 适合在创建时就能提供完整数据、随后主要用于传递和读取的对象，例如请求 DTO、响应 DTO、查询结果和坐标。以 `record Point(int x, int y) {}` 为例，编译器默认提供构造器、`x()` 和 `y()` 访问方法，以及 `equals()`、`hashCode()` 和 `toString()`。[Oracle Record 文档](https://docs.oracle.com/en/java/javase/21/language/records.html)

`record` 是**浅不可变**的。组件对应的字段是 `final`，初始化后无法重新赋值。如果组件引用的是可变列表，列表里的元素仍可增删。需要固定列表内容时，可以在构造时用 `List.copyOf()` 创建不可修改的副本。

## JDK 17 · 密封类与密封接口

`sealed` 配合 `permits` 限制哪些类型可以直接继承某个类或实现某个接口，适合表达分支数量明确、各分支携带不同数据的业务结果。普通类作为直接子类型时，要用 `final`、`sealed` 或 `non-sealed` 表明能否继续继承。`record` 隐式为 `final`。[Oracle 密封类文档](https://docs.oracle.com/en/java/javase/21/language/sealed-classes-and-interfaces.html)

```java
sealed interface LookupResult permits Found, Missing {}

record Found(long id, String name) implements LookupResult {}
record Missing(long id) implements LookupResult {}
```

## JDK 21 · 虚拟线程

虚拟线程在 JDK 21 正式可用。它的核心是**让请求在等待 I/O 时能够释放操作系统线程**。应用仍可按一个请求一个线程编写同步代码，JVM 会在这些请求之间复用载体线程。[Oracle 虚拟线程指南](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)

### 平台线程与虚拟线程

| 维度 | 平台线程 | 虚拟线程 |
| --- | --- | --- |
| 映射关系 | **1:1**。每个平台线程在其生命周期内对应一个操作系统线程 | **M:N**。大量虚拟线程分时复用一组平台线程，这些平台线程称为载体线程 |
| 调度方式 | 操作系统调度 | JVM 将虚拟线程挂载到载体线程，操作系统调度载体线程 |
| 栈与内存 | 每个线程有独立的本地栈，栈大小受平台和配置影响 | 卸载时，Java 调用栈以栈块的形式保存在堆上，栈空间按需增长 |
| 阻塞行为 | 等待期间仍占有对应的操作系统线程 | 遇到支持卸载的阻塞操作时，JVM 挂起虚拟线程并释放其载体 |
| 守护状态 | 可设为守护线程或非守护线程，通常继承创建者的状态 | 始终是守护线程，单独运行时无法阻止 JVM 退出 |

[JDK 21 `Thread` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html) · [Oracle 虚拟线程实现说明](https://blogs.oracle.com/javamagazine/java-virtual-threads/)

### 一次阻塞 I/O 如何释放载体

以读取网络套接字为例。

1. **挂载**。JVM 选一个载体线程，让虚拟线程在它上面执行，直到读操作需要等待数据。
2. **卸载**。虚拟线程挂起，保留调用栈和局部变量。载体线程可以立刻执行其他就绪的虚拟线程。
3. **恢复**。数据就绪后，虚拟线程重新进入调度队列，由同一个或另一个载体接着执行。应用看到的仍是同一个 `Thread`，代码从原来的读操作继续。

因此，服务可以同时等待更多请求，在下游容量允许时提高吞吐量。单个请求等待下游响应的时间仍由网络和下游决定。持续计算的任务会一直使用载体，CPU 密集型任务的并行度仍受可用 CPU 核数限制。[Oracle 虚拟线程调度与适用场景](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)

### 示例 · 让等待时间重叠

两组各执行 40 个任务，每个任务用 `Thread.sleep(200)` 模拟可卸载的等待。4 个平台线程大约要等 10 轮。用 `newVirtualThreadPerTaskExecutor()` 为每个任务创建一个虚拟线程，休眠中的虚拟线程会释放载体，让后续任务也能开始等待。

```java
import java.util.Collections;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

class VirtualThreadDemo {
    public static void main(String[] args) throws Exception {
        measure("Platform threads", Executors.newFixedThreadPool(4));
        measure("Virtual threads", Executors.newVirtualThreadPerTaskExecutor());
    }

    private static void measure(String label, ExecutorService executor) throws Exception {
        try (executor) {
            Callable<Void> task = () -> {
                Thread.sleep(200);
                return null;
            };
            long start = System.nanoTime();
            for (var future : executor.invokeAll(Collections.nCopies(40, task))) {
                future.get();
            }
            long elapsed = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
            System.out.printf("%s: %d ms%n", label, elapsed);
        }
    }
}
```

### JDK 21 的使用边界

- **载体固定（pinning）**。JDK 21 中，在 `synchronized` 块或方法内，或者在本地方法、外部函数调用期间发生阻塞，虚拟线程可能无法卸载。重点排查频繁、耗时的阻塞，可用 JFR 的 `jdk.VirtualThreadPinned` 事件定位。条件允许时把 I/O 移出锁，必须持锁执行长 I/O 时可评估 `ReentrantLock`。部分文件 I/O 也可能因底层实现而在阻塞期间占用载体。[Oracle 虚拟线程调度说明](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- **一个任务一个虚拟线程**。应用按任务创建虚拟线程，JVM 负责复用载体。数据库连接数由连接池控制，下游接口的并发上限可以用 `Semaphore` 控制。[Oracle 虚拟线程使用指南](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- **`ThreadLocal` 的成本随线程数量增长**。小型请求上下文仍可使用 `ThreadLocal`，逐线程缓存大型对象会放大内存开销。只读绑定的请求上下文可以考虑 `ScopedValue`，它在 JDK 21 是预览 API，使用时需要启用预览特性。[Oracle 虚拟线程使用指南](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html) · [JDK 21 `ScopedValue` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ScopedValue.html)
