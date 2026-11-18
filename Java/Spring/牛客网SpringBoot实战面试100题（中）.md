# 牛客网 Spring Boot 实战面试 100 题（中）

---

## 四、AOP 面向切面编程

### AOP 是什么？

把散落在很多类里的同一类逻辑收成一个模块，例如事务、审计日志。业务方法只留自己的流程。Spring 在运行时把这段逻辑织到匹配的方法上，做法是给 Bean 包一层代理。



### 什么是动态代理？

运行时多生成一个对象，对外和目标是同一套方法。调用先进入这个对象，它先执行额外逻辑，再调用目标的原方法。JDK 动态代理生成的是实现同一接口的新类；CGLIB 生成的是目标类的子类。

### 为什么用动态代理实现 AOP 最契合？

Spring AOP 的连接点只有方法执行。动态代理正好接住这次调用，在进原方法前后插入通知，目标类不用改，织入发生在运行时。容器里拿到的就是代理，所以注入出去的 Bean 自带这些逻辑。要拦字段、构造方法，或者容器外面 `new` 出来的对象，代理够不到，那种用 AspectJ 的编译期或加载期织入。

### Spring Boot 默认用哪种动态代理？

CGLIB。`spring.aop.proxy-target-class` 缺省是 `true`，类有没有接口都生成子类代理。改成 `false` 才回到 Spring 原来的规则：有接口用 JDK 动态代理，没有接口用 CGLIB。

### 怎么用一段简易代码看出 Spring AOP 在做什么？

下面这段就是缩小后的 Spring AOP：代理接住调用，通知包住 `method.invoke`。Spring 只是把通知换成拦截器链，Boot 默认用 CGLIB 子类来接住调用，结构一样。

```java
class LogHandler implements InvocationHandler {
    private final Object target;

    LogHandler(Object target) { this.target = target; }

    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("before");
        try {
            Object result = method.invoke(target, args);
            System.out.println("after returning");
            return result;
        } catch (InvocationTargetException e) {
            System.out.println("after throwing");
            throw e.getCause();
        } finally {
            System.out.println("after");
        }
    }
}

OrderService service = (OrderService) Proxy.newProxyInstance(
        OrderService.class.getClassLoader(),
        new Class[]{OrderService.class},
        new LogHandler(new OrderServiceImpl()));
```

调用 `service.save()` 时，打印顺序是 before → 原方法 → after returning → after。原方法抛异常时，after returning 不会打印，变成 after throwing，`finally` 里的 after 仍然执行。

### 连接点、切点、切面是什么意思？

- 连接点：程序执行中的一个位置。Spring AOP 里就是一次方法执行。
- 切点：从这些方法里挑出要拦截的哪些，写的是 AspectJ 表达式，最常用 `execution` 和 `@annotation`。
- 通知：拦到之后做什么。`@Before`、`@After`、`@AfterReturning`、`@AfterThrowing`、`@Around`。
- 切面：切点加上通知，对应一个 `@Aspect` 类。事务就是一个切面。

### `@Before`、`@After`、`@AfterReturning`、`@AfterThrowing`、`@Around` 的执行顺序是怎样的？

同一个切面里，优先级从高到低是 `@Around`、`@Before`、`@After`、`@AfterReturning`、`@AfterThrowing`。`@After` 是 finally，所以实际跑在另两个后置通知后面。

正常返回：Around 前 → Before → 目标方法 → AfterReturning → After → Around 后。

抛异常：Around 前 → Before → 目标方法 → AfterThrowing → After，异常再抛回 Around。

`@Around` 不调用 `proceed()`，目标方法和其余通知都不执行。`@AfterThrowing` 只接收目标方法抛出的异常。多个切面用 `@Order`，值越小越先进入、越后出来。同一个切面里两个同类型通知，顺序不确定。

### 用 AOP 做审计日志要考虑什么？

记的是谁、在什么时间、对哪条业务数据、做了什么、成功还是失败。排错日志和接口访问流水不要放进来。

- 只在需要追责的方法上打注解，用 `@annotation` 去切。`execution` 把所有接口切进去，噪音很大。
- 用 `@Around`。`proceed()` 之后成功和失败都记，异常必须再抛出去。
- 日志和业务事务分开。异步写，或者用 `REQUIRES_NEW`。主业务回滚时审计要留下；写日志失败不要把业务打失败。
- 用户、IP、traceId 在请求线程上先取出来，再丢到异步线程。
- 改前改后的值切面看不到，业务方法放进 `ThreadLocal`，切面读完清掉。
- 密码、手机号脱敏。文件和大报文不记。
- 同类 `this.xxx()`、`private`、`final` 方法拦不到，这些操作不会留下审计。


## 五、Spring 事务管理（4 题）

### 35. Spring 的事务传播机制有哪几种？`REQUIRED`、`REQUIRES_NEW`、`NESTED` 有什么区别？你在项目中怎么选的？

> 7 种。默认 `REQUIRED`。面试真正要分开的是 `REQUIRED`、`REQUIRES_NEW`、`NESTED`。

| 传播行为 | 外层有事务 | 外层没有 |
|----------|------------|----------|
| `REQUIRED`（默认） | 加入 | 新建 |
| `REQUIRES_NEW` | 挂起外层，另开独立事务 | 新建 |
| `NESTED` | 同一事务里打保存点 | 新建 |
| `SUPPORTS` | 加入 | 非事务执行 |
| `NOT_SUPPORTED` | 挂起外层，非事务执行 | 非事务执行 |
| `MANDATORY` | 加入 | 直接抛异常 |
| `NEVER` | 直接抛异常 | 非事务执行 |

三者怎么区分：

| | `REQUIRED` | `REQUIRES_NEW` | `NESTED` |
|--|------------|----------------|----------|
| 关系 | 同一个事务 | 两个物理事务 | 同一个事务 + Savepoint |
| 连接 | 复用 1 个 | 占 2 个 | 复用 1 个 |
| 内层失败，外层 catch | 外层也提交不了，`UnexpectedRollbackException` | 只回滚内层，外层还能提交 | 回到保存点，外层可以继续 |
| 外层最后回滚 | 内层一起没 | 内层已提交的撤不回 | 内层也一起没 |

我怎么选：

- 下单、扣库存、写订单：`REQUIRED`，要同生共死
- 操作日志：`REQUIRES_NEW`，主业务回滚，日志也得留下
- 批量导入，单条失败跳过：`NESTED`，外层必须 catch
- 调外部 HTTP：别占着事务连接，放事务外，或 `NOT_SUPPORTED`

几个坑：`REQUIRES_NEW` / `NESTED` 外层不 catch，异常照样把外层打回滚。循环里套 `REQUIRES_NEW` 会占两个连接，容易把连接池打满。`NESTED` 依赖 JDBC Savepoint，MyBatis 的 `DataSourceTransactionManager` 可以。还有，这两个传播写在同类内部方法上，自调用时注解直接无效。

### 36. `@Transactional` 注解在什么情况下会失效？列举至少 5 种场景。

> 根因就三类：调用没经过代理、代理拦不到这个方法、事务开了但异常没触发回滚。

| 场景 | 现象 | 原因 |
|------|------|------|
| 同类 `this.xxx()` | 注解像没加 | 没走代理 |
| 自己 `new` 出来的对象 | 注解不生效 | 不是容器 Bean |
| 方法不是 `public` | 静默不拦 | Spring 事务默认只拦 public |
| 方法是 `final` | 静默不拦 | CGLIB 重写不了 |
| 注解只写在接口上 | 实现类不生效 | Boot 默认 CGLIB，不看接口注解 |
| 异常被 catch 吃掉 | 提交成功 | 代理看不到异常 |
| 抛受检异常，没写 `rollbackFor` | 不回滚 | 默认只回滚 `RuntimeException` 和 `Error` |
| `@Async` 或新线程 | 内层不在外层事务里 | 事务绑在 `ThreadLocal` |

类是 `final` 时通常不是静默失效，CGLIB 创建代理会直接启动失败。

我写事务默认加 `rollbackFor = Exception.class`。Boot 里不要答「忘了 `@EnableTransactionManagement`」，引入 jdbc / mybatis 会自动开。存储引擎如果是 MyISAM，注解开了也不会回滚。

### 37. 自调用导致事务失效怎么解决？除了把方法拆到另一个类还有别的办法吗？

> 能拆类就拆类。只是事务、又不想拆类，我用 `TransactionTemplate`，不跟代理较劲。

| 办法 | 做法 | 怎么看 |
|------|------|--------|
| 拆到另一个 Bean | 注入另一个 Service 再调 | 首选，边界清楚 |
| 自注入 | `@Autowired @Lazy` 注入自己，调 `self.save()` | 能走代理，自己调自己不好读 |
| `AopContext` | `AopContext.currentProxy()`，要 `exposeProxy = true` | 能用，侵入强 |
| `getBean` | 从容器拿出自己再调 | 同上，更丑 |
| `TransactionTemplate` | 代码块里手动开事务 | 事务场景推荐，不依赖代理 |
| AspectJ 织入 | `mode = AdviceMode.ASPECTJ` | 能拦自调用，项目里很少上 |

```java
transactionTemplate.execute(status -> {
    orderMapper.insert(order);
    return null;
});
```

### 41. 声明式事务和编程式事务各有什么优缺点？你一般在什么场景用编程式事务？

> 常规业务用 `@Transactional`。要在方法中间提交、或者循环里每条独立提交，用 `TransactionTemplate`。

| | 声明式 `@Transactional` | 编程式 `TransactionTemplate` |
|--|-------------------------|------------------------------|
| 代码 | 注解，方法整段包住 | 只包需要事务的代码块 |
| 自调用 | 会失效 | 不走代理，不受影响 |
| 回滚 | 靠异常抛出 | 可以 `setRollbackOnly()`，也能按业务码决定 |
| 缺点 | 粒度粗，异常规则容易踩坑 | 样板代码多，写乱了难读 |

我 90% 用声明式。编程式只用两类场景：批量导入每条单独提交；调第三方之前，本地状态必须先落库，不能等整个方法结束再提交。

---

## 六、Spring MVC 核心技术（5 题）

### 42. Spring MVC 一次请求的完整处理流程是怎样的？从 DispatcherServlet 开始一步步说清楚。

> DispatcherServlet 是前端控制器。它不处理业务，只负责找谁处理、调谁、异常交给谁。

1. 请求先过 Filter（编码、TraceId），再进 `DispatcherServlet.doDispatch()`
2. `HandlerMapping` 按 URL 找到 Controller 方法，拼出 `HandlerExecutionChain`：方法 + 拦截器
3. 找不到就 404，不进后面的拦截器
4. 拦截器 `preHandle`，有一个返回 false 就中断
5. `HandlerAdapter` 解析参数（`@RequestBody` 用 `HttpMessageConverter`）、做 `@Valid` 校验、反射调用 Controller
6. 返回值再写成 JSON。返回 `ModelAndView` 才渲染视图，REST 一般没有这一步
7. `postHandle`，然后 `afterCompletion`，回到 Filter

异常从第 5 步抛出：不走正常返回，也不走 `postHandle`。`DispatcherServlet` 交给 `HandlerExceptionResolver`，其中 `ExceptionHandlerExceptionResolver` 找 `@ControllerAdvice`。`afterCompletion` 仍然会走。

### 43. 拦截器（Interceptor）和过滤器（Filter）的区别是什么？执行顺序是怎样的？

> Filter 是 Servlet 规范，包在 DispatcherServlet 外面；Interceptor 是 Spring MVC 的，包在 Controller 外面。

| | Filter | Interceptor |
|--|--------|-------------|
| 归属 | Servlet | Spring MVC |
| 位置 | `DispatcherServlet` 之前 | 找到 Handler 之后、Controller 前后 |
| 能拿到 | request / response | 还能拿到 `HandlerMethod`，方便按注解做鉴权 |
| 范围 | 所有请求，含静态资源 | 只有映射到 Controller 的请求 |
| 注册 | `FilterRegistrationBean` | `WebMvcConfigurer.addInterceptors` |

```text
请求
→ Filter1 → Filter2
→ DispatcherServlet
→ Interceptor1.preHandle → Interceptor2.preHandle
→ Controller
→ Interceptor2.postHandle → Interceptor1.postHandle
→ Interceptor2.afterCompletion → Interceptor1.afterCompletion
→ Filter2 → Filter1
```

- 多个 Filter：order 小的先进，返回时反过来
- 多个拦截器：注册顺序，`preHandle` 正序，`postHandle` / `afterCompletion` 倒序
- `preHandle` 返回 false：后面的拦截器和 Controller 不走，已经通过的拦截器仍走 `afterCompletion`
- Controller 抛异常：`postHandle` 不走，`afterCompletion` 走，异常参数能拿到

登录校验我放拦截器，因为要看是哪个接口、有没有免登录注解。编码、跨域、TraceId 放 Filter，进不进 Controller 都要做。

### 44. 如何在 Spring Boot 中做统一的参数校验？`@Valid`、`@Validated`、自定义校验注解怎么用？

> DTO 上加约束注解，接口参数加 `@Validated`，失败统一丢给全局异常，不在每个方法里写 if。

| | `@Valid` | `@Validated` |
|--|----------|--------------|
| 来源 | Jakarta Bean Validation | Spring |
| 分组 | 不支持 | 支持 `groups` |
| 我怎么用 | 嵌套对象字段上，触发级联 | Controller 参数上，需要分组时用它 |

```java
@PostMapping("/orders")
public Result create(@Validated(Create.class) @RequestBody OrderDTO dto) { }

public class OrderDTO {
    @NotBlank(groups = Create.class)
    private String orderNo;

    @Valid
    private AddressDTO address; // 嵌套对象必须再加 @Valid
}
```

自定义注解就三件套：注解、`ConstraintValidator`、打到字段上。

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PhoneValidator.class)
public @interface Phone {
    String message() default "手机号格式不对";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Controller：参数加 @Valid 触发校验
@PostMapping("/save")
public Result save(@RequestBody @Valid UserDTO dto) {
    return Result.ok();
}
```


### 45. 全局异常处理怎么实现？

@RestControllerAdvice     
@ExceptionHandler

**① 怎么实现**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result handleValid(MethodArgumentNotValidException ex) {
        String msg = ex.getBindingResult().getFieldError().getDefaultMessage();
        return Result.fail(msg);
    }

    @ExceptionHandler(Exception.class)
    public Result handle(Exception ex) {
        log.error("未处理异常", ex);
        return Result.fail("系统繁忙");
    }
}
```

原理：Controller 抛出的异常被 `DispatcherServlet` 接住，交给 `HandlerExceptionResolver` 链。`ExceptionHandlerExceptionResolver` 找出 `@ControllerAdvice`，按异常类型匹配最具体的 `@ExceptionHandler`，返回值再走消息转换器。

`@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`。只用 `@ControllerAdvice` 又不加 `@ResponseBody`，可能去找视图。

匹配规则是子类优先于父类。可以用 `basePackages` 限制生效范围。

拦不到的：Filter 里抛的异常还没进 DispatcherServlet；没映射上的 404 也不走 Controller。这两类在 Filter 里处理，或落到 `/error`。

### 47. 如何在 Spring Boot 中做接口的幂等性校验？有几种方案？

> 同一请求来多次，结果和来一次一样。按钮置灰只防手抖，防不了超时重试和回调重放。

| 方案 | 做法 | 适合 | 不够的地方 |
|------|------|------|------------|
| 唯一索引 | 业务单号加唯一约束 | 创建订单，最后一道保险 | 只防重复插入，重复更新要靠状态条件；冲突要转成业务提示，别直接 500 |
| Token | 进页面发 token 放 Redis，提交时原子消费 | 表单重复提交 | token 丢了要允许重新拿 |
| 状态机 | `update ... where status = 'UNPAID'`，影响行数是 0 就是重复 | 支付、审核 | 要有明确状态 |
| 分布式锁 | 锁住单号 | 防并发打到同一行 | 锁释放后还能再提交，不是幂等 |

我一般组合用：提交接口用 token 挡重复点击，落库再用唯一索引兜底；支付回调用状态机。

Token 有两个必须说清的点：

- 消费必须原子，用 `SETNX` 或 Lua，不能先 GET 再 DEL，两个请求会一起通过
- 先删 token 再做业务。业务失败要决定能不能重试：允许重试就重新发 token，不允许就把结果记下来，下次同一 key 直接返回上次结果

> 锁解决的是并发，幂等解决的是重复。最后兜底永远在数据库约束或状态条件上，不在 Redis。
