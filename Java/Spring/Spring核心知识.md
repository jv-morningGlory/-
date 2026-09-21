# Spring 核心知识

## 一、Spring 与 Spring Boot 概述

### 面试官：「Spring 和 Spring Boot 啥区别？」

> Spring 是基础框架，核心是 IoC 和 AOP，帮你管对象、做横切。
> Spring Boot 是在 Spring 上面的脚手架，约定优于配置，靠自动配置、Starter、内嵌 Tomcat，把原来一堆 XML、外部容器都省了。
> 一句话：Spring 提供能力，Boot 帮你把能力用起来。

### 面试官：「那约定优于配置是啥意思？举个例子。」

> 框架先给默认值，你按它的规矩走就不用配；只有偏离约定才写配置。
> 比如 `application.yml` 不写 `server.port`，默认就是 8080；包名放启动类下面，它就自动扫 Bean。你非要改端口、改扫描路径，再显式配。

到这儿停。不要展开 AutoConfiguration 源码，除非他追问。

### 面试官：「为什么现在都用 Boot，不用纯 Spring 了？」

抓三个点，别讲故事：

> 1. 内嵌 Tomcat，`java -jar` 就能跑，不用再打 war 丢到外部容器。
> 2. Starter 把依赖版本打包好，引入一个就能用。
> 3. 自动配置：classpath 里有什么，就配什么，不用自己写一堆 Bean。

### 面试官：「Tomcat 和 Feign / RestTemplate 有什么区别？」

> Tomcat 是 Web 服务器，等人来请求，你提供服务。
> Feign 是 HTTP 客户端，你主动去调别人。
> 一个收单，一个下单。

---

## 二、Spring AOP

### 面试官：「AOP 是干什么的？项目里用过吗？」

> 把横切逻辑从业务里抽出来，统一织进去。日志、权限、事务，不用每个方法写一遍。
> 业务方法只干业务，这些事交给切面。

### 面试官：「切面、切点、通知、连接点分别是啥？」

> 连接点是全集：所有能被拦的点，Spring 里主要是方法调用。
> 切点是筛选：用表达式把真正要拦的点挑出来。
> 通知是动作：拦到之后干什么，比如打日志、开事务。
> 切面是组合：切点 + 通知，打包成一个模块。

### 面试官：「五种通知，执行顺序是怎样的？」

> `@Around` 前 → `@Before` → 目标方法 → `@AfterReturning` 或 `@AfterThrowing` → `@After` → `@Around` 后。
> `@After` 类似 finally，成功失败都走，而且在 Returning / Throwing 之后。
> `@Around` 能改返回值，甚至不调目标方法；其他通知做不到。

### 面试官：「项目里一个切面怎么写？」

```java
@Aspect
@Component
public class LogAspect {

    @Pointcut("execution(public * com.example.service.impl..*.*(..))")
    public void servicePointCut() {}

    @Before("servicePointCut()")
    public void logBefore(JoinPoint joinPoint) {
        logger.info("方法: {}, 参数: {}", joinPoint.getSignature().getName(), joinPoint.getArgs());
    }

    @AfterReturning(pointcut = "servicePointCut()", returning = "result")
    public void logAfter(Object result) {
        logger.info("返回: {}", result);
    }
}
```

> `@Aspect` + `@Component` 让 Spring 扫到；`@Pointcut` 圈范围；通知注解挂动作。
> 上面这个是**运行日志**（排错）。业务追责用的**审计日志**写法不同：注解按需打在 Controller，切面异步落库。详见 [审计日志](架构/审计日志.md)。

---

## 三、依赖注入 (DI)

DI 的核心思想：内部使用不关注外部实现，外部实现不影响内部使用，分工解耦。

### 3.1 注入方式对比

| 方式 | 示例 | 特点 |
|------|------|------|
| **字段注入** | `@Autowired private MyRepository repo;` | 使用最多，反射实现 |
| **Setter 注入** | `@Autowired public void setRepo(MyRepository r)` | 可选依赖，可动态更换 |
| **构造方法注入** | `public MyService(MyRepository r)` | 推荐方式，保证不可变，便于测试 |



### 3.2 装配规则

| 注解 | 默认方式 | 支持位置 | 特殊说明 |
|------|---------|---------|---------|
| `@Autowired` | byType，多个则 byName | 字段、构造方法、setter、普通方法 | 配合 `@Qualifier` 可按 id 装配 |
| `@Resource` | byName → byType | 字段、setter | 通过 `name` 属性指定 bean 名称 |

---

## 四、Bean 生命周期

```
实例化 → 属性填充 → Aware 回调 → BeanPostProcessor 前置处理
→ 初始化方法 → BeanPostProcessor 后置处理 → 就绪 → 销毁
```

| 阶段 | 说明 |
|------|------|
| 1. 实例化 | 调用构造方法创建对象 |
| 2. 属性填充 | DI 注入依赖（setter、字段注入） |
| 3. Aware 回调 | `ApplicationContextAware` 等，感知容器环境 |
| 4. `BeanPostProcessor` 前置 | 初始化前加工（生成代理、修改属性） |
| 5. 初始化方法 | `@PostConstruct` → `InitializingBean` → `init-method` |
| 6. `BeanPostProcessor` 后置 | 初始化后加工（AOP 代理在此阶段创建） |
| 7. 就绪 | Bean 可被正常使用 |
| 8. 销毁 | `@PreDestroy` → `DisposableBean` → `destroy-method` |

> AOP 代理在 BeanPostProcessor 后置处理阶段创建。

**初始化方法示例**：

```java
@Service
public class AService {

    @PostConstruct
    public void init() {
        // 依赖注入完成后执行，适合做内部状态初始化
        System.out.println("AService 初始化完成");
    }

    @PreDestroy
    public void destroy() {
        // 容器销毁前执行，适合释放资源
        System.out.println("AService 即将销毁");
    }
}
```

> `@PostConstruct` 在依赖注入完成后立即执行，适合内部初始化。但对于依赖外部资源（Redis、MQ 等）的任务不推荐用 `@PostConstruct`，应该用 `CommandLineRunner`。



---

## 六、Spring Boot 自动配置

### 6.1 启动类注解

```
@SpringBootApplication = @Configuration + @EnableAutoConfiguration + @ComponentScan
```

| 注解 | 来源 | 作用 |
|------|------|------|
| `@Configuration` | Spring | 声明配置类，配合 `@Bean` 注册 Bean |
| `@EnableAutoConfiguration` | Spring Boot | 基于 classpath 自动装配 Bean |
| `@ComponentScan` | Spring | 启用组件扫描，自动发现和注册 Bean |
| `@ConfigurationProperties` | Spring Boot | 批量绑定配置文件属性到 Java Bean |

> `@ConfigurationProperties` 只绑定属性，需配合 `@Component` 或 `@EnableConfigurationProperties` 才能注入容器。

### 6.2 Starter 工作原理

1. **依赖管理**：Starter 是 Maven/Gradle 模块，`pom.xml` 声明一组相关依赖，传递性下载
2. **自动配置**：扫描 classpath 下 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（2.7+）中的配置类
3. **条件注解**：控制配置生效时机

### 6.2.1 为什么 autoconfigure 和 starter 要拆成两个模块

> autoconfigure 根据 classpath 决定配什么 Bean；starter 负责把默认那套 jar 放上去。用户换 jar，就是在改默认约定。

| 模块 | 有没有代码 | 干什么 |
|------|-----------|--------|
| **autoconfigure** | 有 | 写自动配置：看见 classpath 里有什么类，就配什么 Bean |
| **starter** | 通常没有 | 只是依赖聚合：把 autoconfigure + 默认实现 jar 一次拉齐 |

**为什么不合成一个？**

autoconfigure 用 `@ConditionalOnClass` 判断「有没有这个类」，它自己不把实现 jar 写死。starter 才决定默认引入哪个实现。

以 `spring-boot-starter-web` 为例：

- autoconfigure 里准备了 Tomcat / Jetty / Undertow 多套条件配置
- `starter-web` 默认引入 Tomcat
- 用户排除 Tomcat、改引 Jetty，Jetty 那套自动配置就会生效，autoconfigure 不用改

一个 autoconfigure 还可以对应多个 starter（比如短信：阿里云 starter、腾讯云 starter，自动配置只写一份）。

> 功能简单、只有一种实现时，官方也允许合成一个 `xxx-spring-boot-starter`，不必硬拆。

### 6.3 条件注解

| 注解 | 生效条件 |
|------|---------|
| `@ConditionalOnClass` | classpath 中存在指定类 |
| `@ConditionalOnMissingBean` | 容器中不存在指定 Bean |
| `@ConditionalOnProperty` | 配置文件存在指定属性 |
| `@ConditionalOnWebApplication` | 应用为 Web 应用 |

---

## 七、循环依赖与三级缓存

### 7.1 问题场景

```java
@Service
public class ServiceA {
    @Autowired
    ServiceB serviceB;
}

@Service
public class ServiceB {
    @Autowired
    ServiceA serviceA;
}
```

### 7.2 三级缓存

| 缓存级别 | 存放内容 | 说明 |
|---------|---------|------|
| **一级缓存** | 完整 Bean（可直接使用） | `singletonObjects` |
| **二级缓存** | 提前曝光的对象（属性未填充） | `earlySingletonObjects` |
| **三级缓存** | 对象工厂（可能产生 A 或 proxyA） | `singletonFactories` |

### 7.3 解决流程

核心：A 创建 → 提前曝光到三级缓存 → 填充属性时发现需要 B → B 创建时需要 A → 从三级缓存拿到 A 的早期引用 → B 完成 → A 完成。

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

## 八、SpEL 表达式

### 8.1 `#{}` vs `${}`

| 表达式 | 类型 | 说明 |
|--------|------|------|
| `${}` | 属性占位符 | 读取配置文件属性值 |
| `#{}` | SpEL 表达式 | 支持运算、方法调用、引用 Bean |

### 8.2 使用场景

```java
// 注解中使用 SpEL
@Value("#{systemProperties['user.timezone']}")
private String timezone;

@Scheduled(fixedDelayString = "#{${task.interval} * 1000}")
public void dynamicTask() { }

// Kafka 动态获取配置
@KafkaListener(topics = "#{@crmKafkaTopicConfig.index}", ...)
public void batchIndexListener(...) { }
```

```yaml
# 配置文件
app.batch-size: #{10 * 5}
app.data-dir: #{environment['DATA_HOME'] ?: '/tmp/data'}
app.api.url: #{'http://' + '${app.host}' + ':' + '${app.port}' + '/api'}
```

```xml
<!-- XML 中使用 SpEL -->
<property name="maximumPoolSize"
    value="#{T(java.lang.Integer).parseInt(environment['db.pool.max'])}"/>
```

> 注意：AOP 的 `@Pointcut` 表达式（`execution`、`@annotation`）不是 SpEL，是 AspectJ 独有的表达式语法。

---

## 九、日志（Logback / SLF4J）

> Spring Boot 默认日志实现是 **Logback**（配 `logback-spring.xml`）；Log4j2、Logback 都是 SLF4J 的实现，核心机制一致。

### 9.1 核心三件套

| 概念 | 作用 |
|------|------|
| **Logger** | 按"包名"分类的记录器，决定**记什么、什么级别** |
| **Appender** | 决定日志**输出到哪**（控制台、滚动文件等） |
| **Layout/Pattern** | 决定日志**长什么样** |

### 9.2 Logger 与 Root：一棵按包名分的树

logger 按**包名**（`.` 为层级）组成树，`root` 是唯一的根节点 + 兜底默认值，必须存在。

```
root (INFO)               ← 兜底默认级别
├── org.springframework    ← 未单独配置 → 继承 root
└── org.jeecg.modules      ← <logger> 单独管这一支
```

**两条核心规则：**

1. **级别继承**：logger 没显式设 level，就用父级的，一直到 root。
2. **Appender 冒泡**（`additivity` 默认 true）：日志从命中的 logger **一路向上**经过所有祖先的 appender → logger 不挂 appender 也能借 root 的 appender 输出。

```xml
<logger name="org.jeecg.modules" level="DEBUG" />  <!-- 只调级别，输出走 root 的 appender -->

<root level="INFO">
    <appender-ref ref="STDOUT" />
    <appender-ref ref="FILE" />
</root>
```

### 9.3 有效级别与过滤

```
DEBUG < INFO < WARN < ERROR
```

- **有效级别** = 命中 logger 的 level，没有则继承父级直到 root。
- 日志级别 **≥ 有效级别**才输出。

| 类（举例） | 命中 logger | 有效级别 | 打 DEBUG |
|------------|------------|----------|----------|
| `org.jeecg.modules.Xxx` | `org.jeecg.modules` | DEBUG | ✅ |
| `org.springframework.xxx` | 无 → 继承 root | INFO | ❌ |

### 9.4 additivity：防重复输出

给 logger **单独挂 appender** 时，默认仍会冒泡到 root 的 appender → 同一条日志打两遍。设 `additivity="false"` 断链，只走自己的 appender。

### 9.5 实战：让 MyBatis 的 SQL 进日志

SQL 打印是 **MyBatis + Logback 两侧接力**，各管一环：

```
MyBatis 产生 SQL
   │  log-impl = Slf4jImpl    ← MyBatis 配置：SQL 交给 SLF4J
   ▼
SLF4J（logger 名 = 当前 Mapper 接口全限定名）
   ▼
Logback（org.jeecg.modules=DEBUG 继承接住）→ 控制台 + 文件
```

| 配置 | 归属 | 管什么 |
|------|------|--------|
| `mybatis-plus.configuration.log-impl` | application.yml（MyBatis） | SQL **走哪条管道**：`Slf4jImpl`→归 Logback；`StdOutImpl`→绕过 Logback 只进控制台；`NoLoggingImpl`→不输出 |
| `logback-spring.xml` | Logback | 经 SLF4J 进来的日志**按包名怎么输出**（级别 + appender） |

> 为什么 `org.jeecg.modules=DEBUG` 能接住 SQL？MyBatis 用 **Mapper 接口全限定名**作为 SQL 的 logger 名，业务 Mapper 都长在 `org.jeecg.modules` 子树下，被继承覆盖到了。
>
> **易错**：网上流传的 `java.sql.Connection/Statement/PreparedStatement`、`org.apache.ibatis` 对 MyBatis-Plus 打 SQL **无效**（前者是纯 JDBC 时代 logger 名，MyBatis 不往那写；后者是框架自身日志，非 SQL 本体）。真正起作用的是业务 Mapper 包级别。

---

## 十、Spring Boot 扩展点

Spring Boot 在框架的关键节点预留了扩展口，开发者无需修改源码即可插入自定义逻辑。

### 10.1 扩展点全景

```mermaid
flowchart TB
    subgraph L1["第①层：请求拦截"]
        direction LR
        A1["拦截器 preHandle"] --> A2["Controller 方法"] --> A3["拦截器 postHandle"]
    end

    L1 -- "正常返回" --> L2
    L1 -- "抛出异常" --> L2E

    subgraph L2["第②层：响应包装"]
        direction LR
        B1["ResponseBodyAdvice<br/>beforeBodyWrite"] --> B2["拦截器 afterCompletion"]
    end

    subgraph L2E["第②层：异常兜底"]
        direction LR
        C1["@ExceptionHandler"] --> C2["拦截器 afterCompletion"]
    end

    subgraph L3["第③层：启动任务"]
        direction LR
        D1["@PostConstruct"] --> D2["CommandLineRunner"] --> D3["ApplicationReadyEvent"] --> D4["接受外部请求"]
    end

    subgraph L4["第④层：全局工具"]
        direction LR
        E1["ApplicationContextAware<br/>获取 Bean"]
    end

    style A2 fill:#ff9800,color:#fff
    style C1 fill:#f44336,color:#fff
    style D4 fill:#4caf50,color:#fff
```

### 10.2 拦截器（HandlerInterceptor）

```java
@Component
public class AuthInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) throws Exception {
        // Controller 执行前，return false 中断请求
        String token = request.getHeader("Authorization");
        if (!isValid(token)) {
            response.setStatus(401);
            return false;
        }
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler,
                           ModelAndView modelAndView) throws Exception {
        // Controller 执行后、视图渲染前
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                                HttpServletResponse response,
                                Object handler,
                                Exception ex) throws Exception {
        // 请求完全结束后（含视图渲染），ex 为 Controller 抛出的异常
    }
}
```

注册拦截器：

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Autowired
    private AuthInterceptor authInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/**")          // 拦截所有
                .excludePathPatterns("/login", "/public/**");  // 排除
    }
}
```

| 方法 | 时机 | 用途 |
|------|------|------|
| `preHandle` | Controller 执行前 | 权限校验、登录检查 |
| `postHandle` | Controller 执行后、视图渲染前 | 修改 ModelAndView |
| `afterCompletion` | 请求完全结束 | 清理资源、日志记录 |

### 10.3 全局异常处理（@RestControllerAdvice）

```java
@RestControllerAdvice
public class ControllerResponseAdvice implements ResponseBodyAdvice<Object> {

    // ---- ResponseBodyAdvice：统一包装响应体 ----

    @Override
    public boolean supports(MethodParameter returnType, Class converterType) {
        return true;  // 返回 true 才进入 beforeBodyWrite
    }

    @Override
    public Object beforeBodyWrite(Object body, MethodParameter returnType,
                                  MediaType selectedContentType,
                                  Class selectedConverterType,
                                  ServerHttpRequest request,
                                  ServerHttpResponse response) {
        if (body instanceof Response resp) {
            resp.setTraceId(TraceContext.getTraceId());
            resp.setCostTime(System.currentTimeMillis());
        }
        return body;
    }

    // ---- @ExceptionHandler：统一异常捕获 ----

    @ExceptionHandler({Exception.class})
    public Response handleException(HttpServletRequest request,
                                    HttpServletResponse response, Exception e) {
        log.error("全局异常捕获", e);
        return Response.fail(e.getMessage());
    }
}
```

| 机制 | 接口/注解 | 时机 | 用途 |
|------|----------|------|------|
| 响应体增强 | `ResponseBodyAdvice` | Controller 返回后 → 序列化 JSON 前 | 统一包装返回值（traceId、耗时） |
| 异常捕获 | `@ExceptionHandler` | Controller 抛出异常后 | 统一异常格式，避免堆栈泄露 |

> `supports()` 可按条件筛选只包装特定返回值；异常处理也可以按异常类型分流（`@ExceptionHandler(NullPointerException.class)`）。

### 10.4 启动任务（CommandLineRunner / ApplicationRunner）

| 方式 | 接口/注解 | 时机 | 推荐度 |
|------|----------|------|--------|
| `CommandLineRunner` | 接口 `CommandLineRunner` | ApplicationContext 刷新完成后 | 推荐 |
| `ApplicationRunner` | 接口 `ApplicationRunner` | 同上（参数封装为 `ApplicationArguments`） | 推荐 |
| `@EventListener` | `ApplicationReadyEvent.class` | 应用完全启动后 | 可选 |
| `@PostConstruct` | JSR-250 注解 | 依赖注入完成后 | 不推荐 |

**方式一：CommandLineRunner**

```java
@Component
public class CachePreheatRunner implements CommandLineRunner {
    @Autowired
    private ProductCacheService productCacheService;

    @Override
    public void run(String... args) {
        productCacheService.preheatHotProducts();
    }
}
```

**方式二：监听 ApplicationReadyEvent**

```java
@Component
public class ApplicationReadyListener {
    @Autowired
    private ProductCacheService productCacheService;

    @EventListener(ApplicationReadyEvent.class)
    public void onApplicationReady() {
        productCacheService.preheatHotProducts();
    }
}
```

**缓存预热示例**：

```java
@Service
public class ProductCacheService {
    private static final String HOT_PRODUCTS_KEY = "hot:products";

    public void preheatHotProducts() {
        List<Product> hotProducts = productMapper.selectHotProducts(100);
        redisTemplate.opsForValue().set(HOT_PRODUCTS_KEY, hotProducts, 1, TimeUnit.HOURS);
    }
}
```

> **为什么不推荐 `@PostConstruct`？** 此时 Redis 连接池等外部资源可能尚未就绪；如果 Bean 被 AOP 代理，`@PostConstruct` 可能被多次执行。`CommandLineRunner` 在 Spring 上下文完全就绪后才执行，更安全。

**启动时序**：
```
应用启动 → Bean 加载完成 → Spring 上下文就绪 → CommandLineRunner.run() → Web 服务器启动 → 接受外部请求
```

### 10.5 获取 Bean（ApplicationContextAware）

```java
@Component
public class SpringUtil implements ApplicationContextAware {

    private static ApplicationContext applicationContext;

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) {
        SpringUtil.applicationContext = applicationContext;
    }

    public static ApplicationContext getApplicationContext() {
        return applicationContext;
    }

    @SuppressWarnings("unchecked")
    public static <T> T getBean(String name) {
        return (T) applicationContext.getBean(name);
    }
}
```

> 适用场景：多线程/非 Spring 管理的类中需要获取 Bean；策略模式按名称动态获取实现类。注意 `static` 变量持有 `ApplicationContext` 是安全的——它本身是单例。

### 10.6 Bean 初始化与销毁（@PostConstruct / @PreDestroy）

```java
@Service
public class AService {

    @PostConstruct
    public void init() {
        // 依赖注入完成后执行，适合内部状态初始化
    }

    @PreDestroy
    public void destroy() {
        // 容器销毁前执行，适合释放资源
    }
}
```

> `@PostConstruct` 适合 Bean 内部初始化；依赖外部资源（Redis、MQ）的任务用 `CommandLineRunner`。

### 10.7 扩展点选择速查

| 需求 | 扩展点 |
|------|--------|
| 请求鉴权、日志记录 | 拦截器 `HandlerInterceptor` |
| 统一返回值包装 | `ResponseBodyAdvice` |
| 全局异常兜底 | `@ExceptionHandler` |
| 容器启动后初始化 | `CommandLineRunner` |
| 非 Spring 管理的类获取 Bean | `ApplicationContextAware` |
| Bean 内部状态初始化 | `@PostConstruct` |

## 十一、常用注解速查

| 分类 | 注解 | 作用 |
|------|------|------|
| **Bean 定义** | `@Component` | 通用组件 |
| | `@Service` | 业务层组件 |
| | `@Repository` | 数据访问层（含异常转换） |
| | `@Controller` | Web 控制器 |
| | `@RestController` | REST 控制器 = `@Controller` + `@ResponseBody` |
| **依赖注入** | `@Autowired` | 按类型自动装配 |
| | `@Resource` | 按名称装配（JSR-250） |
| | `@Qualifier` | 指定 Bean 名称 |
| | `@Primary` | 首选 Bean |
| | `@Lazy` | 延迟初始化 |
| **配置** | `@Configuration` | 配置类 |
| | `@Bean` | 方法返回值注册为 Bean |
| | `@ConfigurationProperties` | 配置文件属性绑定 |
| **条件** | `@ConditionalOnClass` | 类存在时生效 |
| | `@ConditionalOnMissingBean` | Bean 不存在时生效 |
| | `@ConditionalOnProperty` | 属性存在时生效 |
| **生命周期** | `@PostConstruct` | 初始化回调 |
| | `@PreDestroy` | 销毁回调 |


## 十二、面试：常用注解怎么答

面试官问"你用过哪些 Spring Boot 注解"，不要逐个背名字，按**使用场景**分类回答，体现你有体系。

### 15.1 启动类三合一

```java
@SpringBootApplication  // = @Configuration + @EnableAutoConfiguration + @ComponentScan
```

| 拆解 | 作用 |
|------|------|
| `@Configuration` | 标记配置类，`@Bean` 注册组件 |
| `@EnableAutoConfiguration` | 根据 classpath 自动装配（核心） |
| `@ComponentScan` | 扫描当前包及子包的 `@Component` 等 |

### 15.2 Bean 注册（四个 stereotype）

| 注解 | 场景 | 面试加分点 |
|------|------|-----------|
| `@Component` | 通用组件 | 基础注解 |
| `@Service` | 业务层 | 语义化，和 `@Component` 功能一样 |
| `@Repository` | DAO 层 | **额外功能**：自动转换数据库异常为 Spring 的 `DataAccessException` |
| `@Controller` / `@RestController` | Web 层 | `@RestController` = `@Controller` + `@ResponseBody` |

> `@Repository` 是唯一有附加能力的 stereotype：通过 `PersistenceExceptionTranslationPostProcessor` 将数据库异常统一转换。

### 15.3 依赖注入

```java
// 字段注入（最常用但不推荐）
@Autowired
private UserService userService;

// 构造器注入（推荐，Spring 4.3+ 可省略 @Autowired）
private final UserService userService;
public UserController(UserService userService) {
    this.userService = userService;
}

// 按名称注入
@Autowired @Qualifier("userServiceImpl")
private UserService userService;

// 延迟注入（解决循环依赖 / 加速启动）
@Lazy
private HeavyService heavyService;
```

### 15.4 参数获取

| 注解 | 场景 | 示例 |
|------|------|------|
| `@Value` | 注入配置值 / SpEL | `@Value("${app.name}")` |
| `@ConfigurationProperties` | 批量绑定配置 | `@ConfigurationProperties(prefix = "app")` |
| `@PathVariable` | REST 路径参数 | `/user/{id}` → `@PathVariable Long id` |
| `@RequestParam` | URL 查询参数 | `?name=xx` → `@RequestParam String name` |
| `@RequestBody` | JSON 请求体 | `@RequestBody UserDTO dto` |

### 15.5 条件装配与自动化

| 注解 | 场景 |
|------|------|
| `@ConditionalOnClass` | 有这个类才装配（如 Redis 依赖存在才配 RedisTemplate） |
| `@ConditionalOnMissingBean` | 用户没自定义 Bean 才用默认配置 |
| `@ConditionalOnProperty` | 配置文件有某属性才生效（开关控制） |
| `@Profile` | 指定环境生效（dev / test / prod） |

### 15.6 异步与定时任务

```java
// 启动类加 @EnableAsync + @EnableScheduling
@SpringBootApplication
@EnableAsync
@EnableScheduling
public class App {}

// 异步
@Async
public CompletableFuture<String> doAsync() { ... }

// 定时
@Scheduled(cron = "0 0 2 * * ?")  // 每天凌晨2点
public void scheduledTask() { ... }

@Scheduled(fixedDelay = 5000)  // 上次结束后5秒再执行
public void fixedDelayTask() { ... }
```

### 15.7 配置三件套（自定义 Starter 核心，面试高频追问）

`@ConfigurationProperties`、`@EnableConfigurationProperties`、`@ConditionalOnProperty` 这三个是 Spring Boot「外部化配置」的核心，自定义 Starter 时几乎必用，也是面试官追问「你了解自动配置原理吗」的标准考点。

**1. `@ConfigurationProperties` —— 批量绑定配置**

对比 `@Value` 逐个注入，`@ConfigurationProperties` 把**同前缀的一组配置**一次性绑到一个 POJO：

```yaml
# application.yml
app:
  name: order-service
  port: 8080
  enable-redis: true
```

```java
@Data
@Component                                // 简单场景：直接注册为 Bean
@ConfigurationProperties(prefix = "app")  // 绑定 app.* 配置
public class AppProperties {
    private String name;
    private Integer port;
    private Boolean enableRedis;          // 松散绑定：enable-redis → enableRedis
}
```

> **松散绑定（Relaxed Binding）**：`enable-redis`、`ENABLE_REDIS`、`enableRedis` 都能映射到 `enableRedis` 字段——这是 `@ConfigurationProperties` 独有的能力，`@Value` 不支持。

| 对比 | `@Value` | `@ConfigurationProperties` |
|------|----------|---------------------------|
| 注入方式 | 单个字段 | 批量绑定整个对象 |
| 松散绑定 | ❌ | ✅ |
| SpEL 表达式 | ✅ | ❌ |
| 元数据提示（IDE 自动补全） | ❌ | ✅ |
| 校验支持 | ❌ | ✅（配合 `@Validated`） |
| 适用场景 | 偶尔取一两个值 | 结构化配置（Starter、多参数模块） |

**2. `@EnableConfigurationProperties` —— 注册配置类为 Bean**

`@ConfigurationProperties` 标记的类**本身不会自动成为 Bean**，需要二选一：

- 在该类上加 `@Component`（简单场景，类在扫描包内），**或**
- 在配置类上用 `@EnableConfigurationProperties` 显式注册（Starter 场景）

```java
@Configuration
@EnableConfigurationProperties(AppProperties.class)  // 显式导入为 Bean
public class AppConfig { }
```

> **为什么 Starter 必须用 `@EnableConfigurationProperties` 而不是 `@Component`？**
> Starter 的类通常不在应用的 `@ComponentScan` 扫描范围内，加 `@Component` 根本扫不到。`@EnableConfigurationProperties` 底层通过 `@Import` 显式导入，不受包扫描限制——这正是它存在的根本原因。

**3. `@ConditionalOnProperty` —— 配置开关**

根据配置属性值决定 Bean **是否装配**，常用于功能开关：

```java
@Bean
@ConditionalOnProperty(
    prefix = "app.cache",
    name = "type",
    havingValue = "redis",     // app.cache.type=redis 时才装配
    matchIfMissing = false      // 配置缺失时不装配（默认 false）
)
public CacheManager redisCacheManager() { ... }
```

| 参数 | 作用 |
|------|------|
| `prefix` | 属性前缀 |
| `name` / `value` | 属性名（可多个） |
| `havingValue` | 期望值，匹配才生效（不填则**只要属性存在**就生效） |
| `matchIfMissing` | 配置完全缺失时是否生效（默认 `false`，即缺失则不装配） |

**三者配合：自定义 Starter 典型写法**

```java
// 1. 定义配置属性（不加 @Component，交给 @EnableConfigurationProperties）
@Data
@ConfigurationProperties(prefix = "my.starter")
public class MyStarterProperties {
    private Boolean enabled = true;
    private String name;
}

// 2. 自动配置类（在 resources/META-INF/spring/...AutoConfiguration.imports 注册）
@Configuration
@EnableConfigurationProperties(MyStarterProperties.class)                      // 启用绑定
@ConditionalOnProperty(prefix = "my.starter", name = "enabled", havingValue = "true")  // 开关控制
public class MyStarterAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean  // 用户没自定义才用默认实现
    public MyService myService(MyStarterProperties properties) {
        return new MyService(properties.getName());
    }
}
```

> **面试一句话总结**：`@ConfigurationProperties` **绑配置**、`@EnableConfigurationProperties` **注册配置类**（解决包扫描不到的问题）、`@ConditionalOnProperty` **控开关**——自定义 Starter 三件套。

---

### 15.8 面试回答模板

> "我按使用场景分几类来说：
> 1. **启动类**：`@SpringBootApplication`，它是三个注解的合体
> 2. **Bean 注册**：`@Service`、`@Repository`（注意它的异常转换能力）、`@RestController`
> 3. **注入**：`@Autowired` 按类型、`@Qualifier` 按名称、`@Lazy` 延迟加载
> 4. **参数绑定**：`@Value` 单个、`@ConfigurationProperties` 批量（松散绑定）
> 5. **条件装配**：`@ConditionalOnClass`、`@ConditionalOnMissingBean`，这是自动配置的核心
> 6. **异步定时**：`@Async` + `@Scheduled`
> 7. **配置三件套**：`@ConfigurationProperties` + `@EnableConfigurationProperties` + `@ConditionalOnProperty`，写自定义 Starter 必用
>
> 实际项目里最常用的是前四类，条件装配和配置三件套主要在写 Starter 或框架级配置时用。"
