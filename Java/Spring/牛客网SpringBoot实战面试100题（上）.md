# 牛客网 Spring Boot 实战面试 100 题（上）


---

## 一、Spring Boot 基础与核心原理（13 题）

### 1. spring、springboot区别

spring是一个框架，特点是ioc和aop
springboot 是在对spring封装的一个脚手架，目的是简化开发人员的使用，特点是：内置tomcat容器，starter， 约定优于配置，自动装配。

Starter：一站式引入依赖和版本
约定优于配置：给默认端口、默认扫描、默认配置文件
自动装配：看 classpath 和配置，按条件创建 Bean
内置 Tomcat：把 Web 容器嵌进 jar，不用外挂服务器



### 2. `@SpringBootApplication` 注解内部由哪几个注解构成？各自负责什么？

configuration：  将类注册成一个 bean
enableautoconfiguration： 开启自动装配（看 classpath 和配置，按条件创建 Bean）
compantscan： 需要扫描那些包




### 4. Spring Boot 的启动流程是怎样的？`SpringApplication.run()` 内部做了哪些关键步骤？


推断类型： 判断springboot项目（普通。响应式，servlet web）
加载扩展： 使用spi的思想，加载spring.factory下的类 （有很多的扩展类都是这个时候被加载的）
准备环境： 准备一个 enviroment ，把所有的参数都收集起来（命令行、系统、yml、jvm）
创建容器： 创建一个空的容器
refresh： 实例化bean，注册到容器中
回调runner：   applicationrunner  commandLineRunner  ，给开发者预留的 插槽，比如缓存预热





### 7. Spring Boot 有几种注入 Bean 的方式？各有什么优缺点？

> 三种方式：**构造器注入、Setter 注入、字段注入（`@Autowired` 打在字段上）**。
>
> ```java
> // ① 构造器注入（推荐）——单构造器时 @Autowired 可省略
> @Component
> public class OrderService {
>     private final UserService userService;
>     private final PayService payService;
>
>     public OrderService(UserService userService, PayService payService) {
>         this.userService = userService;
>         this.payService = payService;
>     }
> }
>
> // ② Setter 注入
> @Component
> public class OrderService {
>     private UserService userService;
>
>     @Autowired
>     public void setUserService(UserService userService) {
>         this.userService = userService;
>     }
> }
>
> // ③ 字段注入（不推荐）
> @Component
> public class OrderService {
>     @Autowired
>     private UserService userService;
> }
> ```
>


### 8. Spring Boot 中 `@ConfigurationProperties` 和 `@Value` 的区别是什么？什么时候用哪个？

> ```java
> // @Value —— 一个一个取
> @Component
> public class RedisConfig {
>     @Value("${spring.redis.host}")
>     private String host;
>
>     @Value("${spring.redis.port}")
>     private int port;
>
>     @Value("${spring.redis.password:}")  // 默认空字符串
>     private String password;
> }
>
> // @ConfigurationProperties —— 按 prefix 批量绑定
> @Component
> @ConfigurationProperties(prefix = "spring.redis")
> public class RedisProperties {
>     private String host;      // 自动绑定 spring.redis.host
>     private int port;         // 自动绑定 spring.redis.port
>     private String password;  // 自动绑定 spring.redis.password
>     // getter/setter
> }
> ```
>


### 9. Spring Boot 支持哪些配置文件格式？`.properties` 和 `.yml` 加载优先级是怎样的？

> Spring Boot 支持 `.properties` 和 `.yml`（`.yaml` 和 `.yml` 等同）两种格式。
>
> **优先级：`.properties` > `.yml`。** 两个文件同时存在且 key 相同时，`.properties` 的值生效。
>

### 10. Spring Boot 多环境配置怎么实现？你在项目中怎么切换 dev / test / prod 环境？

> **传统方式（纯 Spring Boot）：** 用 `application-{profile}.yml` 按环境拆配置文件。
>
> ```text
> application.yml           ← 公共配置
> application-dev.yml       ← 开发环境
> application-test.yml      ← 测试环境
> application-prod.yml      ← 生产环境
> ```
>
> ```yaml
> # application.yml 里指定激活哪个环境
> spring:
>   profiles:
>     active: dev
> ```
>
> ---
>
> **项目实际方式（Nacos）：** 配置放 Nacos 服务端，本地只配 Nacos 地址和 profile，不同环境用 namespace 隔离。
>

## 二、自动配置与 Starter 机制（8 题）

### 14. Spring Boot 的自动装配原理是什么？从 `@EnableAutoConfiguration` 到最终加载配置类的完整链路是怎样的？

> 一句话：**注解触发 → 读配置文件 → 加载候选类 → 条件过滤 → 注册 Bean。**
>
> **① 入口：`@EnableAutoConfiguration`**
>
> ```java
> @SpringBootApplication
>     ├── @SpringBootConfiguration
>     ├── @EnableAutoConfiguration    // ← 自动装配入口
>     └── @ComponentScan
>
> // @EnableAutoConfiguration 内部
> @AutoConfigurationPackage
> @Import(AutoConfigurationImportSelector.class)  // ← 关键
> public @interface EnableAutoConfiguration { }
> ```
>
> **② 读配置文件：`AutoConfigurationImportSelector`**
>
> 从所有 jar 包中读取候选自动配置类（可能有 100+ 个）：
>
> ```properties
> # Spring Boot 2.x：META-INF/spring.factories（key-value 格式）
> org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
>   org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration,\
>   org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration,\
>   ...
>
> # Spring Boot 3.x：META-INF/spring/...AutoConfiguration.imports（每行一个类名）
> org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
> org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration
> ```
>
> **③ 条件过滤（核心）：** 不是读出来就全部加载，要过三层过滤：
>
> ```java
> // 过滤一：@ConditionalOnClass —— classpath 里有没有这个类
> @ConditionalOnClass(DataSource.class)   // 没引入数据库依赖 → 不加载
> public class DataSourceAutoConfiguration { }
>
> // 过滤二：@ConditionalOnMissingBean —— 容器里有没有这个 Bean
> @ConditionalOnMissingBean
> @Bean
> public DataSource dataSource() { }      // 用户自己定义了 → 不加载
>
> // 过滤三：@ConditionalOnProperty —— 配置开关
> @ConditionalOnProperty(prefix = "spring.redis", name = "enabled", havingValue = "true")
> public class RedisAutoConfiguration { }  // 没配或配了 false → 不加载
> ```
>
> **④ 注册 BeanDefinition：** 过滤后剩下的配置类注册到容器，在 `refresh()` 时实例化。
>
> **完整链路：**
>
> ```text
> @SpringBootApplication
>   └→ @EnableAutoConfiguration
>        └→ @Import(AutoConfigurationImportSelector)
>             └→ selectImports()
>                  └→ 读 spring.factories / AutoConfiguration.imports（100+ 个候选类）
>                       └→ @ConditionalOnClass 过滤（classpath 有没有）
>                       └→ @ConditionalOnMissingBean 过滤（用户有没有自定义）
>                       └→ @ConditionalOnProperty 过滤（配置开关）
>                            └→ 剩下的注册为 BeanDefinition → refresh() 时实例化
> ```
>
> **面试答法（四步说清楚）：** `@EnableAutoConfiguration` 触发 → `AutoConfigurationImportSelector` 读配置文件拿到候选类 → 条件注解过滤 → 剩下的注册为 Bean。

### 16. `@ConditionalOnClass`、`@ConditionalOnMissingBean`、`@ConditionalOnProperty` 这些条件注解在自动装配中怎么协作的？

> 三个注解各管一层过滤：
>
> | 注解 | 判断什么 | 什么时候生效 |
> |---|---|---|
> | **`@ConditionalOnClass`** | classpath 里有没有这个类 | 引入了对应依赖才生效 |
> | **`@ConditionalOnMissingBean`** | 容器里有没有这个 Bean | 用户没自定义才生效，避免覆盖用户的 |
> | **`@ConditionalOnProperty`** | 配置文件里某个值是什么 | 配置开关控制是否生效 |
>
> ```java
> @AutoConfiguration
> @ConditionalOnClass(RedisOperations.class)   // ① 引了 redis 依赖才往下走
> @EnableConfigurationProperties(RedisProperties.class)
> public class RedisAutoConfiguration {
>
>     @Bean
>     @ConditionalOnMissingBean(name = "redisTemplate")  // ② 用户没自定义才创建
>     public RedisTemplate<String, Object> redisTemplate(
>             RedisConnectionFactory factory) {
>         RedisTemplate<String, Object> template = new RedisTemplate<>();
>         template.setConnectionFactory(factory);
>         return template;
>     }
> }
> ```
>
> **三层过滤流程：**
>
> ```
> 100+ 个候选自动配置类
>     │
>     ▼ @ConditionalOnClass（第一道门）
>     │  没引入 spring-data-redis → RedisAutoConfiguration 淘汰
>     │  没引入 mybatis → MybatisAutoConfiguration 淘汰
>     │
>     ▼ @ConditionalOnMissingBean（第二道门）
>     │  用户自己定义了 DataSource → 自动配置的 DataSource 不创建
>     │  用户自己定义了 RedisTemplate → 自动配置的 RedisTemplate 不创建
>     │
>     ▼ @ConditionalOnProperty（第三道门）
>        配置了 enabled=false → 不加载
>        最终真正生效的配置类
> ```
>
### 17. 如何排除某个不想用的自动配置？比如不想用默认的 DataSource？

> 三种方式：
>
> ```java
> // ① @SpringBootApplication 注解上排除（最常用）
> @SpringBootApplication(exclude = {
>     DataSourceAutoConfiguration.class,
>     DataSourceTransactionManagerAutoConfiguration.class
> })
> public class MyApp { }
>
> // ② @EnableAutoConfiguration 上排除（拆开写时用）
> @EnableAutoConfiguration(exclude = {DataSourceAutoConfiguration.class})
> ```
>
> ```yaml
> # ③ 配置文件排除（不用改代码，不同环境排除不同的）
> spring:
>   autoconfigure:
>     exclude:
>       - org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
>       - org.springframework.boot.autoconfigure.jdbc.DataSourceTransactionManagerAutoConfiguration
> ```
>
>
> **实际项目中最常用第一种**。

### 18. 如果你自己封装一个公司内部的 Starter，步骤是怎样的？需要注意什么？

> **① 建两个模块（官方推荐结构）：**
>
> ```text
> xxx-spring-boot-starter           ← 空壳模块，只做依赖聚合
>   └── pom.xml（引入 autoconfigure + 第三方依赖）
>
> xxx-spring-boot-autoconfigure     ← 核心逻辑
>   ├── XxxProperties.java          ← 配置属性类
>   ├── XxxAutoConfiguration.java   ← 自动配置类
>   ├── XxxService.java             ← 核心功能
>   └── META-INF/spring/...AutoConfiguration.imports
> ```
>
> **② 核心代码：**
>
> ```java
> // 配置属性类
> @ConfigurationProperties(prefix = "xxx.sms")
> public class SmsProperties {
>     private String url;
>     private String appKey;
>     private String appSecret;
>     // getter/setter
> }
>
> // 自动配置类
> @AutoConfiguration
> @ConditionalOnClass(SmsService.class)
> @EnableConfigurationProperties(SmsProperties.class)
> public class SmsAutoConfiguration {
>
>     @Bean
>     @ConditionalOnMissingBean
>     public SmsService smsService(SmsProperties props) {
>         return new SmsService(props.getUrl(), props.getAppKey(), props.getAppSecret());
>     }
> }
> ```
>
> ```properties
> # 3.x：META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
> com.company.sms.autoconfigure.SmsAutoConfiguration
> ```
>
> ```xml
> <!-- starter 模块只做依赖聚合 -->
> <dependencies>
>     <dependency>
>         <groupId>com.company</groupId>
>         <artifactId>xxx-spring-boot-autoconfigure</artifactId>
>     </dependency>
> </dependencies>
> ```
>
> **③ 使用方引入后配一下就能用：**
>
> ```xml
> <dependency>
>     <groupId>com.company</groupId>
>     <artifactId>xxx-spring-boot-starter</artifactId>
> </dependency>
> ```

### 19. Starter 中的自动配置类和用户自己定义的 Bean，谁的优先级更高？如果用户想覆盖 Starter 的默认 Bean 怎么做？

> **用户的 Bean 优先级更高。** Spring Boot 设计原则：用户定义的优先，自动配置的后备。
>
> 原因是自动配置类的 `@Bean` 方法都加了 `@ConditionalOnMissingBean`，容器里已有同类型 Bean 就不创建。
>
> ```java
> @AutoConfiguration
> public class RedisAutoConfiguration {
>     @Bean
>     @ConditionalOnMissingBean(name = "redisTemplate")  // 容器里没有才创建
>     public RedisTemplate<String, Object> redisTemplate() {
>         return new RedisTemplate<>();
>     }
> }
> ```
>
> **用户覆盖 Starter 默认 Bean 的三种方式：**
>
> ```java
> // 方式一：自己定义同类型 Bean（最常用）
> @Configuration
> public class MyRedisConfig {
>     @Bean
>     public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
>         RedisTemplate<String, Object> template = new RedisTemplate<>();
>         template.setConnectionFactory(factory);
>         template.setKeySerializer(new StringRedisSerializer());
>         return template;
>     }
> }
> ```
>
> ```yaml
> # 方式二：通过配置文件覆盖属性
> spring:
>   data:
>     redis:
>       host: 192.168.1.100
> ```
>
> ```java
> // 方式三：排除整个自动配置类
> @SpringBootApplication(exclude = {RedisAutoConfiguration.class})
> ```

## 三、IoC 容器与 Bean 生命周期

### 22. IoC（控制反转）你是怎么理解的？它解决了什么问题？

> **IoC（Inversion of Control）**——对象的创建和依赖管理不由你自己 new，而是交给 Spring 容器来管。"控制"指的是对象创建和依赖关系的管理权，以前自己 new（正转），现在交给容器（反转）。
>
> **它解决了对象之间的硬耦合问题**——你只声明需要什么，Spring 负责创建和注入。换个实现改配置就行，不用改业务代码。

### 23. Spring 容器启动时，Bean 的完整生命周期是怎样的？每一步都在做什么？

> **核心四阶段：实例化 → 属性注入 → 初始化 → 销毁。**
>
> ```text
> ① 实例化（new）
>    ↓
> ② 属性注入（@Autowired、setter）
>    ↓
> ③ BeanNameAware / BeanFactoryAware / ApplicationContextAware 回调
>    ↓
> ④ BeanPostProcessor.postProcessBeforeInitialization()  ← 前置处理
>    ↓
> ⑤ @PostConstruct 方法（InitializingBean.afterPropertiesSet）  ← 初始化
>    ↓
> ⑥ init-method（自定义初始化方法）
>    ↓
> ⑦ BeanPostProcessor.postProcessAfterInitialization()  ← 后置处理（AOP 代理在这里生成）
>    ↓
> ⑧ Bean 就绪，可以使用
>    ↓
> ⑨ @PreDestroy 方法（DisposableBean.destroy）  ← 销毁
>    ↓
> ⑩ destroy-method（自定义销毁方法）
> ```
>

### 24. `BeanFactory` 和 `ApplicationContext` 的区别是什么？你平时用的是哪个？

> **`BeanFactory`** 是 Spring 最底层的容器接口，只提供最基本的 Bean 管理。**`ApplicationContext`** 是它的子接口，在基础上加了一堆高级功能。平时开发一般都用 `ApplicationContext`。
>

### 25. `@Component` 和 `@Bean` 的区别是什么？什么场景用 `@Bean`？

| 维度 | `@Component` | `@Bean` |
|------|-------------|---------|
| **作用位置** | 类上 | 方法上（必须在 `@Configuration` 类内） |
| **注册方式** | 类路径扫描（Spring 自动发现） | 手动声明，显式调用工厂方法 |
| **归属权** | 标注的类必须**你自己能改源码** | 适用于**第三方类**（改不了源码） |
| **灵活性** | 单一用途，全量扫描注册 | 可加条件判断、循环创建多个实例 |

> 一句话：**能改源码用 `@Component`，改不了或需要灵活控制用 `@Bean`**。

### 26. Bean 的作用域有哪些？`singleton`、`prototype`、`request`、`session` 分别在什么场景使用？

| 作用域 | 生命周期 |
|--------|---------|
| **singleton**（默认） | 容器内只有一个实例 |
| **prototype** | 每次 `getBean()` 都新建 |
| **request** | 每个 HTTP 请求一个（仅 Web） |
| **session** | 每个 HTTP Session 一个（仅 Web） |
| **application** | 整个 ServletContext 一个 |
| **websocket** | 每个 WebSocket 会话一个 |

### 27. 如果一个 `prototype` 作用域的 Bean 被注入到 `singleton` 的 Bean 中，会发生什么？怎么解决？

> singleton 在容器里只有一个实例，所以只会被创建一次；prototype 的特性（每次向容器获取都是新创建）就丢失了。
>
> **解决办法：**

```java
// 方案一：ObjectProvider（推荐）
@Service
public class OrderService {
    @Autowired
    private ObjectProvider<OrderContext> orderContextProvider;

    public void handle() {
        OrderContext ctx = orderContextProvider.getObject();  // 每次都是新的
    }
}

// 方案二：手动获取
@Service
public class OrderService {
    @Autowired
    private ApplicationContext ctx;

    public void handle() {
        OrderContext ctx2 = ctx.getBean(OrderContext.class);  // 每次都是新的
    }
}
```

### 28. Spring 怎么解决循环依赖的？三级缓存各自存的是什么？为什么必须是三级，两级行不行？

| 缓存级别 | 存放内容 | 说明 |
|---------|---------|------|
| **一级缓存** | 完整 Bean（可直接使用） | `singletonObjects` |
| **二级缓存** | 提前曝光的对象（属性未填充） | `earlySingletonObjects` |
| **三级缓存** | 对象工厂（可能产生 A 或 proxyA） | `singletonFactories` |

```mermaid
flowchart TB
    subgraph L1["第①层：A 创建"]
        direction LR
        A1["1.实例化 A"] --> A2["2.A 入三级缓存 📦 L3:{A→λ}"] --> A3["3.填充 A 属性"]
    end

    L1 -- "发现需注入 B" --> L2

    subgraph L2["第②层：B 创建"]
        direction LR
        B1["4.查缓存找 B: L1❌ L2❌ L3❌"] --> B2["5.实例化 B"] --> B3["6.B 入三级缓存 📦 L3:{A→λ, B→λ}"] --> B4["7.填充 B 属性"]
    end

    L2 -- "发现需注入 A → 查缓存" --> L3

    subgraph L3["第③层：三级缓存命中"]
        direction LR
        C1["8.查缓存找 A: L1❌ L2❌ L3✅"] --> C2["9.getObject() 生成 A 早期引用"] --> C3["10.A 早期引用 → 二级缓存<br/>📦 L2:{A} L3:{B→λ}"]
    end

    L3 -- "B 拿到 A 的早期引用" --> L4

    subgraph L4["第④层：B 完成"]
        direction LR
        D1["11.B 属性填充完成"] --> D2["12.B 初始化"] --> D3["13.B → 一级缓存<br/>📦 L1:{B} L2:{A}"]
    end

    L4 -- "A 拿到完整 B" --> L5

    subgraph L5["第⑤层：A 完成"]
        direction LR
        E1["14.A 属性填充完成"] --> E2["15.A 初始化"] --> E3["16.A → 一级缓存<br/>📦 L1:{A,B} L2:空 L3:空 ✅"]
    end

    style C1 fill:#ff9800,color:#fff
    style E3 fill:#4caf50,color:#fff
    style A2 fill:#e3f2fd
    style B3 fill:#e3f2fd
    style C3 fill:#fff3e0
```

---

### 29. 构造器注入的循环依赖能解决吗？

> **不能。** 三级缓存需要先把 Bean 实例化后才能放入，而构造器注入时对象还没实例化完成（卡在构造方法等参数），没有半成品可缓存，所以无法破环。 
