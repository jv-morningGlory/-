# JVM 基本知识

## 一、JDK、JRE、JVM

JDK 包含 JRE，JRE 包含 JVM。JVM 只认 `.class`，同一份字节码能在不同系统的 JVM 上跑，跨平台靠的是 JVM，不是源码。

| 概念 | 是什么 | 谁需要 |
|------|--------|--------|
| JDK | JRE 加开发工具（`javac`、`jps`、`jstack`） | 开发 |
| JRE | JVM 加核心类库 | 只运行 |
| JVM | 执行字节码 | — |

JDK 11 起不再单独发布 JRE。要通用运行环境就装完整 JDK；要小、要自带、要裁模块，才用 `jlink`。

---

## 二、内存结构

常考。先画共享和私有，再讲堆怎么切。

```text
线程共享：堆、方法区
线程私有：虚拟机栈、本地方法栈、程序计数器
```

| 区域 | 存什么 |
|------|--------|
| 堆 | 对象实例和数组 |
| 方法区 | 已加载类的信息：类名、字段、方法、运行时常量池。JDK 8 起实现是元空间 |
| 虚拟机栈 | 每个方法一个栈帧 |
| 本地方法栈 | native 方法。HotSpot 里和虚拟机栈合在一起实现 |
| 程序计数器 | 当前线程下一条字节码的地址。线程切换后靠它回到原来的位置 |

元空间不是搬出 JVM。还是这个进程的内存，只是不在 `-Xmx` 里。不设 `-XX:MaxMetaspaceSize` 会一直向操作系统要。

### 堆怎么分代

堆这块地方谁都一样。里面怎么切，看回收器。

| 怎么切 | JDK 9 之前 | G1（JDK 9 起默认） |
|--------|------------|-------------------|
| 物理布局 | 年轻代、老年代各一块连续空间 | 整堆切成等大的 Region，一块临时充当某一代 |
| 年轻代 | Eden + 两个 Survivor，默认 8:1:1 | 若干 Region，标成 Eden 或 Survivor |
| 老年代 | 单独一块 | 若干 Region，不必和年轻代连着 |

JDK 9 之前默认是 Serial、Parallel，面试先画这张。8:1:1 来自 `-XX:SurvivorRatio=8`。始终有一个 Survivor 是空的，只留这一块做复制目标，浪费大约 10%，不是一半。

新对象进 Eden。Eden 满了做 Minor GC：Eden 和 From 里还活着的对象复制到 To，年龄加 1，然后 Eden 和 From 清空，From 和 To 对调。

G1 没有固定的 8:1:1。超过 Region 一半的大对象进 Humongous，算在老年代。怎么收见「四、垃圾回收」。

---

## 三、类加载



### 加载过程

| 阶段 | 做什么 |
|------|--------|
| 加载 | 找到字节流，生成 `Class` 对象 |
| 验证 | 查 class 文件合不合法。很少往下拆 |
| 准备 | 给静态变量分配内存，赋默认值（`0`、`null`、`false`） |
| 解析 | 常量池里的符号引用换成直接引用。可以推迟到第一次使用 |
| 初始化 | 执行 `<clinit>`：按源码顺序做静态赋值、执行静态代码块 |

符号引用是字面量描述，直接引用是内存里的实际位置。

准备阶段的默认值，和初始化阶段程序写的值，不是同一步。编译期就能确定的 `static final` 基本类型和字符串，准备阶段就是最终值，不进 `<clinit>`。`static final` 指向一个 `new` 出来的对象，仍然在 `<clinit>` 里赋值。

### `<clinit>` 按源码顺序执行

```java
public class InitOrder {
    private static int y;
    private static InitOrder instance = new InitOrder();
    private static int x = 0;

    private InitOrder() {
        x++;
        y++;
    }

    public static InitOrder getInstance() {
        return instance;
    }

    public static void main(String[] args) {
        InitOrder obj = InitOrder.getInstance();
        System.out.println(obj.x); // 0
        System.out.println(obj.y); // 1
    }
}
```

准备阶段 `x`、`y` 都是 0。`<clinit>` 里先 `new`，构造把两者都加成 1，然后 `x = 0` 把 `x` 盖回去。所以 x 是 0，y 是 1。

把 `x = 0` 挪到 `instance` 前面，构造发生在赋值之后，结果变成 1 和 1。

### 三个加载器

JDK 9 起是这三个，JDK 21 没变。Extension 取消，换成 Platform。

| 加载器 | 加载什么 |
|--------|----------|
| Bootstrap | 最核心的，如 `String`。Java 里是 `null` |
| Platform | 其余 JDK 自带的，如 `DriverManager` |
| Application | 项目 classpath 上的 jar |

### 双亲委派

先交给父加载器，父加载器加载不了，自己再加载。父加载器为空就交给 Bootstrap。

目的就一个：下层换不掉 `java.lang.String`。

### 打破双亲委派

常考的是 JDBC。

`java.sql.DriverManager` 是 JDK 的类，由 Platform 加载。它要加载的不是自己，是第三方实现的 `java.sql.Driver`，比如 `com.mysql.cj.jdbc.Driver`。这个类在项目的 jar 里，只有 Application ClassLoader 看得见。

Platform 加载不到它。`DriverManager` 调用 `Thread.currentThread().getContextClassLoader()`，拿到的是 Application ClassLoader，再让这个加载器去加载那个 `Driver`。

线程上为什么是 Application ClassLoader：JVM 启动时，把加载主类的加载器设到主线程上。子线程创建时复制父线程的。所以业务线程上拿到的是 Application ClassLoader，不是 Platform。

---

## 四、垃圾回收

常考的是判断方法、三种算法、现在的默认收集器。GC Roots 的边界、年轻代为什么不浪费一半、G1 还停不停顿，是追问。

### 怎么判断是垃圾

| 方法 | 做法 | HotSpot |
|------|------|---------|
| 引用计数 | 引用加减，到 0 就回收 | 不用。循环引用时计数不为 0，收不掉 |
| 可达性分析 | 从 GC Roots 顺着引用走，走不到的可回收 | 实际用的 |

GC Roots 是起点，不是「所有被引用的对象」。口诀：栈、静态、常量、本地、锁。

| Root | 是什么 |
|------|--------|
| 虚拟机栈里引用的对象 | 局部变量、参数 |
| 方法区静态属性 | `static` 字段 |
| 方法区常量引用 | 例如 `static final` 指向的对象 |
| 本地方法栈里的引用 | JNI 握住的对象 |
| `synchronized` 锁住的对象 | 锁还没放，对象不能收 |
| JVM 内部引用 | 基本类型的 `Class`、系统类加载器等 |

局部变量和 `static` 字段是起点。实例字段是引用链上的边，不是 Root。两个对象互相引用、但都不连到 Root，照样回收。

### 三种算法

| 算法 | 做法 | 代价 | 用在哪 |
|------|------|------|--------|
| 复制 | 存活对象拷到另一块，原来的整块清空 | 要留一块空地 | 年轻代。对象多半活不久，拷的少 |
| 标记-清除 | 标出垃圾再清 | 有碎片，分配变慢 | CMS 的老年代。已从 JDK 14 移除 |
| 标记-整理 | 标出存活对象，挪到一端，清掉边界外 | 要移动对象 | 老年代。存活多，不适合对半复制 |

年轻代为什么不是浪费 50%，见上面的 8:1:1。

### 收集器

| 版本 | 默认 |
|------|------|
| JDK 8 | Parallel Scavenge + Parallel Old，偏向吞吐 |
| JDK 9 起到现在 | G1。ZGC 在 JDK 21 可以分代，低延迟才换，不是默认 |

CMS 是老面试题：老年代并发标记清除，碎片多，并发失败会退化成 Full GC。拿它和 G1 比时，说碎片和停顿预期，不要说 CMS 还是现在的默认。

**G1** 把堆切成等大的 Region（1MB 到 32MB），同一代的 Region 不必连续。

| Region | 用途 |
|--------|------|
| Eden / Survivor | 年轻代 |
| Old | 长期存活 |
| Humongous | 超过 Region 一半的大对象，直接算在老年代 |

年轻代回收会收掉全部年轻 Region，仍然 STW。Mixed GC 在此之外，再挑垃圾最多的一部分老年代 Region。Full GC 是整堆停顿，失败兜底，不是正常路径。

G1 的目标是停顿可控，不是零停顿。`-XX:MaxGCPauseMillis=200` 是期望，不是保证。

`-XX:InitiatingHeapOccupancyPercent=45`：整个 Java 堆占用到这个比例，启动并发标记。不是只看老年代。标记完成、垃圾够多，才做 Mixed GC。它不是「一到 45% 就 Mixed GC」。



### 启动参数设置

三处可以设，别混。

**JVM 参数**写在 `-jar` 前面，只给虚拟机。Spring 读不到 `-Xmx`。

```text
java -Xms512m -Xmx512m -Xss1m -XX:MaxMetaspaceSize=256m -jar app.jar
```

`-Xms` 初始堆，`-Xmx` 最大堆，两个设成一样。`-Xss` 是每个平台线程的栈。没有 `-S`。

**Spring 参数**两种写法。`-D` 写在 `-jar` 前，`--` 写在 jar 名后面。没有 `-server.port`。

```text
java -Dserver.port=8080 -jar app.jar --spring.profiles.active=prod
```

**环境变量**在启动进程之前设。Spring 把大写加下划线对上配置名：`SERVER_PORT` 就是 `server.port`，`SPRING_PROFILES_ACTIVE` 就是 `spring.profiles.active`。

```powershell
$env:SPRING_PROFILES_ACTIVE = "prod"
java -jar app.jar
```

谁覆盖谁，高的赢：

| 层 | 例子 |
|----|------|
| 命令行 | `--server.port=8080` |
| 系统属性 | `-Dserver.port=8080` |
| 环境变量 | `SERVER_PORT=8080` |
| profile 配置 | `application-prod.yml`，jar 外盖过 jar 里 |
| 默认配置 | `application.yml` |

部署环境是另一层。常见 local、dev、test、prod，用 `spring.profiles.active` 选哪一份 `application-{profile}.yml`。选中的文件盖过 `application.yml` 里的同名项。
