# JVM 基本知识

## 1. JDK、JRE、JVM

| 概念 | 职责 | 例子 |
| --- | --- | --- |
| JDK | 提供 Java 运行环境和开发工具 | 用 `javac` 编译，用 `jstack` 查看线程栈 |
| JRE | 提供 JVM 和运行程序所需的类库 | 运行已编译的 Java 程序 |
| JVM | 加载类、执行字节码、管理运行时内存 | HotSpot 是一种 JVM 实现 |

Java 源码编译成字节码后，可在不同操作系统上支持相应 class 文件版本的 JVM 中运行。自 JDK 11 起，Oracle 停止单独提供 JRE 下载。应用也可以用 `jlink` 打包包含所需模块的运行时镜像。[Oracle JDK 11 迁移指南](https://docs.oracle.com/en/java/javase/11/migrate/)

## 2. 运行时内存

| 区域 | 归属 | 存放内容 |
| --- | --- | --- |
| 堆 | 线程共享 | 对象实例和数组 |
| 方法区 | 线程共享 | 类结构、方法信息和每个类的运行时常量池 |
| Java 虚拟机栈 | 线程私有 | 每次 Java 方法调用的栈帧，包含局部变量表和操作数栈等 |
| 本地方法栈 | 线程私有 | 执行本地方法所需的栈，实现由 JVM 决定 |
| 程序计数器 | 线程私有 | 当前执行的 JVM 指令地址。执行本地方法时，其值未定义 |

方法区是 JVM 规范定义的逻辑区域。JDK 8 起，HotSpot 将类元数据主要放在本机内存中的**元空间**。它属于 JVM 进程的内存开销，由 `-XX:MaxMetaspaceSize` 单独限制，Java 堆由 `-Xmx` 限制。[JVM 运行时数据区规范](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5)

## 3. 类加载与初始化

| 阶段 | 负责什么 |
| --- | --- |
| 加载 | 取得类的字节流，创建对应的 `Class` 对象。 |
| 验证 | 检查 class 文件结构、字节码等是否符合 JVM 约束。 |
| 准备 | 创建静态字段，并赋予类型默认值，如 `0`、`null`、`false`。 |
| 解析 | 将类名、字段名等符号引用解析为 JVM 可使用的运行时引用；解析可以延迟。 |
| 初始化 | 先设置带 `ConstantValue` 属性的静态字段，再执行类的 `<clinit>`（如果有）。 |

验证、准备、解析属于链接。静态字段的显式赋值和静态代码块通常按源码顺序在 `<clinit>` 中执行。编译期常量（如 `static final int SIZE = 10`）可通过 `ConstantValue` 设置。由 `new` 创建对象的静态字段仍在 `<clinit>` 中赋值。[JVM 类加载与初始化规范](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html)

### 初始化顺序示例

```java
public class InitOrder {
    private static int y;
    private static InitOrder instance = new InitOrder();
    private static int x = 0;

    private InitOrder() {
        x++;
        y++;
    }

    public static void main(String[] args) {
        System.out.println(x); // 0
        System.out.println(y); // 1
    }
}
```

准备后 `x` 和 `y` 都是 `0`。初始化 `instance` 时，构造方法先把两者加到 `1`，接下来的 `x = 0` 又将 `x` 重置。把 `x = 0` 移到 `instance` 前面，输出就变成 `1`、`1`。

### 类加载器与双亲委派

| JDK 9 起的内建加载器 | 常见职责 |
| --- | --- |
| Bootstrap | 加载核心类，如 `String`。这类类的 `getClassLoader()` 返回 `null`。 |
| Platform | 加载部分平台类，如 `java.sql.DriverManager`；接替早期 Extension 加载器。 |
| Application | 加载应用类路径或应用模块路径上的类。 |

默认的 `loadClass` 先检查类是否已加载，再委派给父加载器，最后才尝试自己加载。父加载器为 `null` 时会尝试 Bootstrap。这样，应用依赖里的同名类不会经由默认流程顶替已由上层加载的核心类。[ClassLoader 文档](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html)

**JDBC 驱动发现。** `DriverManager` 初始化时通过 SPI 查找驱动，使用触发初始化的线程的上下文类加载器，因此可以发现应用依赖里的驱动。普通应用的上下文类加载器通常是应用类加载器，框架或容器也可以显式设置它。[DriverManager 文档](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/DriverManager.html)

## 4. 垃圾回收

### 对象什么时候可回收

HotSpot 从 **GC Roots** 出发追踪引用。常见起点有活动线程栈中的对象引用、JNI 引用和 JVM 内部引用。存活类的静态字段也可能让对象保持可达。两个对象即使互相引用，只要从任何 Root 都不可达，就可以被回收；单纯的引用计数会被这种循环引用卡住。

### 三种基础算法

| 算法 | 过程 | 主要代价 |
| --- | --- | --- |
| 复制 | 将存活对象移到目标空间，再回收源空间 | 需要预留复制空间。存活对象少时，复制量也少。 |
| 标记-清除 | 标记存活对象，回收未标记的空间 | 容易产生碎片，CMS 的老年代回收采用过这种做法。 |
| 标记-整理 | 标记存活对象，再移动对象以腾出连续空间 | 需要移动对象并更新引用。 |

### 分代布局与 G1

| 布局 | 年轻代 | 老年代 |
| --- | --- | --- |
| Serial、Parallel 等传统分代布局 | Eden 和两个 Survivor | 独立的老年代空间 |
| G1 | 若干等大小 Region，充当 Eden 或 Survivor | 若干 Old Region。大对象可以占用一个或多个连续的 Humongous Region。 |

传统分代布局中，年轻代 GC 会将 Eden 和当前 Survivor 中仍存活的对象复制到另一个 Survivor，符合晋升条件的对象进入老年代。两块 Survivor 的角色随后对调。若按 Eden 与单块 Survivor 的比例 `8:1` 配置，三块空间就是 `8:1:1`，作为复制目标的单块 Survivor 约占年轻代的十分之一。实际比例受收集器和自适应配置影响。

JDK 8 的服务端配置通常默认使用 Parallel。自 JDK 9 起，G1 成为服务端配置的默认收集器。CMS 已在 JDK 14 移除。JDK 21 也提供低停顿的分代 ZGC。[G1 默认收集器变更](https://openjdk.org/jeps/248) · [CMS 移除](https://openjdk.org/jeps/363) · [分代 ZGC](https://openjdk.org/jeps/439)

| G1 回收阶段 | 回收范围 |
| --- | --- |
| Young GC | 回收年轻代 Region，应用线程需要暂停。 |
| Mixed GC | 回收年轻代 Region，并选取部分收益较高的老年代 Region。 |
| Full GC | 整堆停顿回收，通常是常规回收无法满足分配需求时的兜底。 |

G1 默认按老年代占用情况自适应调整 **IHOP**，即触发并发标记的占用阈值。自适应模式初期使用 `-XX:InitiatingHeapOccupancyPercent` 的值，默认 `45`。并发标记完成后，才会根据候选 Region 的回收收益决定是否进入 Mixed GC。`-XX:MaxGCPauseMillis=200` 是停顿时间目标。[Oracle G1 调优指南](https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-g1-garbage-collector1.html)

## 5. 启动参数速查

```text
java -Xms512m -Xmx512m -Xss1m -XX:MaxMetaspaceSize=256m -Dserver.port=8080 -jar app.jar --spring.profiles.active=prod
```

| 参数 | 位置 | 作用 |
| --- | --- | --- |
| `-Xms` / `-Xmx` | `-jar` 前 | 初始堆大小 / 最大堆大小。示例将两者设为相同值。 |
| `-Xss` | `-jar` 前 | 平台线程的栈大小。 |
| `-XX:MaxMetaspaceSize` | `-jar` 前 | 限制类元数据可使用的本机内存。 |
| `-Dserver.port=8080` | `-jar` 前 | 设置 Java 系统属性，Spring Boot 可将其读作配置。 |
| `--spring.profiles.active=prod` | JAR 文件名后 | 传给应用的命令行参数，激活 Spring Boot 的 `prod` profile。 |
| `SERVER_PORT` / `SPRING_PROFILES_ACTIVE` | 启动进程前设置 | 通过环境变量提供 Spring Boot 配置。 |

在这里列出的来源中，Spring Boot 默认按 **命令行参数 → Java 系统属性 → 环境变量 → 配置文件** 的顺序取值，靠前的优先。激活 `prod` 后，同一配置位置下的 `application-prod.yml` 会覆盖 `application.yml` 的同名项。默认搜索位置中，外部配置文件也优先于 JAR 内配置。[Spring Boot 外部化配置](https://docs.spring.io/spring-boot/reference/features/external-config.html)

排查内存和 GC 问题见 [JVM 调优实战题](Jvm调优实战题.md)。
