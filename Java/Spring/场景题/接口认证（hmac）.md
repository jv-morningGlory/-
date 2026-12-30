# 接口鉴权设计（HMAC）

系统 A 提供订单接口，系统 B 要调用。A 在执行业务之前要确认**请求确实来自 B、B 有权调用这个接口，而且这次请求没有被重放。**

**给每个调用系统分配独立凭证和接口权限。** A 给 B 发放 `appId` 和 `appSecret`，B 每次请求都用密钥签名。A 在 Filter 中验签、查权限并检查请求是否已用过，全部通过才交给 Controller。密钥只保存在双方，实际请求走 HTTPS。

## 一次请求怎么走

```mermaid
flowchart TB
    Register["接入时 · A 给 B 分配应用凭证并授予接口权限"]
    Sign["每次调用 · B 生成时间戳和 nonce<br/>用自己的密钥为请求签名"]
    Filter["收到请求 · A 的 Filter 读取请求头和原始请求体"]
    Verify{"应用可用、时间有效、验签通过？"}
    Authorize{"应用有权访问当前接口？"}
    Replay{"本次 nonce 首次使用？"}
    Accept["写入已认证的调用方身份 · 进入 Controller"]
    Reject["拒绝请求 · 不执行接口业务"]

    Register --> Sign --> Filter --> Verify
    Verify -->|通过| Authorize
    Verify -->|失败| Reject
    Authorize -->|有权限| Replay
    Authorize -->|无权限| Reject
    Replay -->|是| Accept
    Replay -->|否| Reject
```

## 具体怎么做

### 1. 在 A 里登记调用方和授权接口

以 B 调用 `POST /open/orders` 为例，A 保存一条应用记录，给 B 发放 `appId = partner-001` 和独立密钥。假设应用记录的内部主键是 `1001`，A 再添加一条授权记录，令 `open_app_id = 1001`、`api_code = POST /open/orders`。

这样，B 在请求里只传公开的 `appId`，A 用它查到系统 B 的密钥和状态，再用应用内部主键（授权表里的 `openAppId`）查它能调用的接口。B 停用或过期后，A 可以在应用查询阶段直接拒绝请求。

### 2. B 给每次请求签名

B 先准备好**实际发送的请求体**，再生成当前时间戳和一个新的随机值 `nonce`。B 用自己的 `appSecret` 对下面的内容计算 HMAC。

```text
appId + 时间戳 + nonce + HTTP 方法 + 接口路径 + 原始请求体
```

签名覆盖方法、路径和请求体，因此换接口或修改请求体都会导致验签失败。时间戳和 nonce 也要一起签，防止有人替换它们后重放请求。B 最后把应用标识、时间戳、nonce 和签名放进请求头。 [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104.html)

### 3. A 在 Filter 中完成三项检查

| 检查 | A 怎么处理 | 拒绝场景 |
| --- | --- | --- |
| **身份和请求完整性** | 检查时间戳是否在允许窗口内。按 `appId` 查到有效应用，用它的密钥对收到的内容重算 HMAC，并比较签名。 | 凭证无效、应用已停用、请求过期或验签失败 |
| **接口权限** | 根据应用内部主键和「HTTP 方法 + 路径」查授权。 | B 的签名正确，但 B 没有这个接口的权限 |
| **防止重放** | 验签和授权都通过后，尝试写入 `(appId, nonce)`，由数据库唯一约束保证并发请求只能写入一次。记录保留到签名有效期结束。 | 同一个已通过的请求再次送达，nonce 已被占用 |

时间戳限制旧请求能被接受多久，nonce 阻止有效窗口内的重复提交。业务重试应生成新的 nonce。如果下单操作本身也需要防止重复执行，再用订单号或独立的业务幂等键保证。

### 4. 让业务代码使用已认证的身份

Filter 通过检查后，把 `OpenCaller` 放进请求属性，并把缓存的原始请求体交还给下游。Controller 直接使用这个身份执行业务。如果还需要判断某笔订单是否属于 B，可以在 Service 中判断，或者用 Aspect 统一做这类资源权限检查。
