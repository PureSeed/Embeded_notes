**WebSocket 解决的是“HTTP 只能客户端主动请求、服务器无法主动推送”的问题。核心思想是：借 HTTP 握手建立连接，然后升级成全双工长连接，双方随时可以主动发消息，开销小、延迟低。**

# 1. 是什么

> **WebSocket 是一个在单个 TCP 连接上实现“全双工通信”的协议，让服务器可以主动向客户端推送数据。**

它通过 HTTP 的 `Upgrade` 机制“升级”而来，但升级后就不再是 HTTP 了。

--------

# 2. 解决的最本质最核心的问题

### 2.1 HTTP 的根本限制：只能客户端主动

HTTP 是**请求-响应**模型：
```text
客户端：给我数据        → 
                      ← 服务器：给你
客户端：再给我数据      →
                      ← 服务器：给你
```
**服务器不能主动说“我有新数据了，给你”。** 必须是客户端先问。

### 2.2 没有 WebSocket 时，怎么实现“服务器推送”？
**方案 1：轮询（Polling）**
```text
客户端：有数据吗？   → 服务器：没有
（等 1 秒）
客户端：有数据吗？   → 服务器：没有
（等 1 秒）
客户端：有数据吗？   → 服务器：有，给你
```
问题：**大量无效请求**，浪费带宽和服务器资源，延迟最高 1 秒。频繁轮询浪费资源。要么用户请求一下，就响应一下。要么是用户无感知，默默请求

**方案 2：长轮询（Long Polling）**
```text
客户端：有数据吗？   → 服务器：（挂起，不立即回）
                      ... 等有数据了才回
                      ← 服务器：有，给你
客户端：再问一次     → 服务器：（挂起）
```
问题：**每次收到数据后还要重新建连接**，HTTP 头部开销大，服务器要维持大量挂起连接。

**方案 3：Comet / SSE（Server-Sent Events）**
服务器可以持续推送，但**只能服务器→客户端单向**，客户端不能通过同一连接发数据。

一般在浏览器中，图文用HTTP，进入游戏切换成websocket协议（）；浏览器在TCP协议建立连接之后，先用HTTP协议进行一次通信，如果这个时候是普通的HTTP请求，那就继续用HTTP进行交互，如果是想进行websocket连接，这个时候就可以升级成websocket协议，走websocket握手流程

### 2.3 WebSocket 的解法：一次握手，双向通道
```text
客户端：HTTP 请求，带 Upgrade: websocket   就是请求升级成websocket协议
服务器：101 Switching Protocols
—— 之后这条 TCP 连接变成全双工 ——
客户端 ←→ 服务器   双方随时可以主动发消息
```

**最本质的问题**：
> **HTTP 的请求-响应模型下，服务器无法主动推送数据，只能靠轮询/长轮询，浪费资源、延迟高、开销大。WebSocket 解决的是：如何在 Web 环境里建立一个真正的双向实时通道，让服务器和客户端都能主动发消息。**

--------
# 3. 核心思想

### ① 借用 HTTP 完成握手，然后“脱离”HTTP

WebSocket 连接是这样建立的：
```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```
服务器回：
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```
**101 之后，这条 TCP 连接就不再是 HTTP 了**，双方按 WebSocket 帧格式通信。

**为什么用 HTTP 握手？** 为了穿过防火墙、代理、CDN——它们认识 HTTP 的 80/443 端口，不认识自定义协议。**借 HTTP 的门进去，进去后走自己的路。**

### ② 全双工：双方都能主动发
```text
客户端 ──→ 服务器   随时
服务器 ──→ 客户端   随时
```
不需要“你问我才答”，这是和 HTTP 最本质的区别。

### ③ 长连接 + 低开销
- 一次握手，连接一直保持
- 每帧头部只有 **2~14 字节**（对比 HTTP 每次请求几百字节头部）
- 适合高频小消息

### ④ 基于消息帧，不是字节流
WebSocket 有“帧”的概念，一条消息可能分多帧，但应用层看到的是**完整消息**，不需要自己处理粘包/拆包（对比裸 TCP）。

---
# 4. 应用场景

### ① 实时聊天 / IM
- 微信网页版、在线客服、聊天室
- 双方随时发消息，需要全双工

### ② 实时数据推送
- 股票行情、加密货币价格
- 体育比分直播
- 实时协作（Google Docs 多人编辑）

### ③ 在线游戏
- 多人在线游戏的实时状态同步
- 需要低延迟双向通信

### ④ 实时通知 / 告警
- 网页上的消息提醒、系统告警
- 服务器主动推给浏览器

### ⑤ IoT 设备与云端的双向通信
- 浏览器/App 通过 WebSocket 连云端，云端再转发给设备
- **很多 MQTT Broker 支持 WebSocket 接入**，因为浏览器不能直接开 TCP 连 MQTT，但可以开 WebSocket

----
# 5. 重要知识点
### 1. HTTP 握手 + 101 升级（最核心）

#### 1.1 为什么最重要
这是 WebSocket 的“入口”。**不理解握手，就不知道 WebSocket 和 HTTP 到底是什么关系。**

#### 1.2 握手全过程（必须能画出来）
```text
客户端                                         服务器
  │                                              │
  │  ── HTTP GET /chat HTTP/1.1 ──────────────→  │
  │     Host: example.com                        │
  │     Upgrade: websocket          ← 关键       │
  │     Connection: Upgrade         ← 关键       │
  │     Sec-WebSocket-Key: dGhl...  ← 随机 16 字节 base64 │
  │     Sec-WebSocket-Version: 13                │
  │                                              │
  │  ←── HTTP/1.1 101 Switching Protocols ─────  │
  │      Upgrade: websocket                      │
  │      Connection: Upgrade                     │
  │      Sec-WebSocket-Accept: s3pPLMBiTxaQ9k... │
  │                                              │
  │  ══════ 之后这条 TCP 连接变成 WebSocket ══════ │
  │  ←──────── 双向帧通信 ──────────────────────→ │
```

#### 1.3 必须理解的三个点

**① 为什么用 HTTP 握手** 
因为**防火墙、代理、CDN 只认 HTTP 的 80/443 端口**。自定义协议会被拦截。
> **借 HTTP 的门进去，进去后走自己的路。**

**② `Sec-WebSocket-Key` / `Sec-WebSocket-Accept` 是干什么的**
- 客户端发一个**随机 16 字节**的 base64 字符串（Key）
- 服务器把 Key 拼上一个固定字符串 `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`，做 SHA-1，再 base64，得到 Accept
- 客户端验证 Accept 对不对
**作用不是加密，是“确认对方真的懂 WebSocket”**，防止普通 HTTP 服务器误接受升级请求。这是协议层的一个“防呆”设计。

**③ 101 之后就不是 HTTP 了**
```text
101 之前：HTTP 请求/响应
101 之后：WebSocket 帧，和 HTTP 没有任何关系
```
**这条 TCP 连接被“征用”了**，不再走 HTTP 解析。这是很多人误解的地方——以为 WebSocket 是“特殊 HTTP”，其实只是**借 HTTP 建立连接**。

#### 1.4常见坑
- **以为 WebSocket 是 HTTP 的扩展**：不是，握手后完全独立
- **反向代理没配 Upgrade**：Nginx/CDN 默认不透传 `Upgrade` 头，需要显式配置，否则握手失败
- **以为握手能带认证**：可以带 Cookie/Header，但很多浏览器 API 不支持自定义 Header，常用 URL 参数或子协议传 token


### 2. 全双工 vs 请求-响应（本质区别）

#### 2.1 必须能讲清的区别

| |HTTP|WebSocket|
|---|---|---|
|通信模型|请求-响应|**全双工**|
|谁先发|只能客户端|**双方随时**|
|连接|短连接（或 keep-alive 复用）|**长连接**|
|头部开销|每次几百字节|每帧 2~14 字节|
|服务器主动推送|❌ 不能（要轮询）|✅ 能|

#### 2.2 为什么全双工重要
```text
HTTP 轮询：
  客户端：有吗？ → 服务器：没有
  客户端：有吗？ → 服务器：没有
  客户端：有吗？ → 服务器：有
  浪费大量无效请求，延迟高
WebSocket：
  服务器：有新数据了 → 客户端
  客户端：收到，我也有事要说 → 服务器
  双方随时，低延迟
```
**核心一句话**：
> **HTTP 是“你问我答”，WebSocket 是“两个人打电话，谁都能随时说话”。**

#### 2.3 常见坑
- **以为全双工就是“多线程”**：不是，同一条 TCP 连接上双向传输，不需要两条连接
- **在 WebSocket 上再做请求-响应**：可以，但要用消息 ID 自己实现“请求-响应配对”，协议本身不提供


### 3. 帧格式（Frame）

#### 3.1 为什么重要
WebSocket 的所有数据都以“帧”为单位传输。**理解帧，才能理解粘包、分片、掩码、控制帧。**

#### 3.2 帧结构（简化版）
```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|     Extended payload length continued, if payload len == 127  |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               |Masking-key, if MASK set to 1  |
+-------------------------------+-------------------------------+
| Masking-key (continued)       |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
```

#### 3.3 必须记住的字段
**① opcode（操作码）：这一帧是什么**

|opcode|含义|类型|
|---|---|---|
|`0x0`|Continuation（分片的后续帧）|数据帧|
|`0x1`|**Text**（UTF-8 文本）|数据帧|
|`0x2`|**Binary**（二进制）|数据帧|
|`0x8`|**Close**（关闭）|控制帧|
|`0x9`|**Ping**|控制帧|
|`0xA`|**Pong**|控制帧|

**日常只用 `0x1`（文本）和 `0x2`（二进制）发数据，`0x8` 关闭，`0x9/0xA` 心跳。**

**② MASK（掩码位）：客户端必须掩码**
```text
客户端 → 服务器：MASK = 1（必须）
服务器 → 客户端：MASK = 0（必须）
```
**这是协议强制规定**，不是可选。原因：防止缓存投毒攻击（早期代理缓存被恶意利用）。

**③ Payload length：负载长度**
- 0~125：直接存在 7 位里
- 126：后面 2 字节表示长度（最大 65535）
- 127：后面 8 字节表示长度（最大 2^63）

**④ FIN：是不是最后一帧**
```text
FIN = 1：这是完整消息（或分片的最后一帧）
FIN = 0：还有后续帧
```
日常大多数消息 **FIN=1，一帧搞定**。大消息才分片。

#### 3.4 常见坑
- **以为一帧就是一条消息**：不一定，大消息会分片（FIN=0 + Continuation 帧）
- **自己实现协议时忘了掩码**：客户端必须掩码，服务端必须不掩码，否则对方拒绝
- **控制帧（Ping/Pong/Close）不能分片**：必须 FIN=1，payload ≤ 125 字节


### 4. 连接生命周期（四个事件）

#### 4.1 必须会的四个状态
```text
new WebSocket(url)
        │
        ▼
    ┌────────┐
    │  OPEN  │  onopen：握手成功，可以发消息了
    └────┬───┘
         │
         ▼
    ┌────────┐
    │MESSAGE │  onmessage：收到消息
    └────┬───┘
         │
         ▼
    ┌────────┐
    │ CLOSE  │  onclose：连接关闭（正常/异常）
    └────────┘
         
    任何时候出错 → onerror
```

#### 4.2 浏览器 API 示例（必须会写）
```javascript
const ws = new WebSocket('wss://example.com/chat');
ws.onopen = () => {
    console.log('连接建立');
    ws.send('hello');                    // 发文本
    ws.send(new Uint8Array([1,2,3]));    // 发二进制
};
ws.onmessage = (event) => {
    if (typeof event.data === 'string') {
        console.log('文本消息:', event.data);
    } else {
        console.log('二进制消息:', event.data);  // Blob 或 ArrayBuffer
    }
};
ws.onclose = (event) => {
    console.log('关闭:', event.code, event.reason, event.wasClean);
    // wasClean = true：正常关闭（收到 Close 帧）
    // wasClean = false：异常断开（网络断、服务器崩）
};
ws.onerror = (event) => {
    console.error('错误', event);
};
```

#### 4.3 常见坑
- **在 `onopen` 之前 `send`**：会抛异常，必须等 `onopen`
- **`onclose` 里不重连**：生产环境必须处理，否则断线后永远连不回来
- **`onerror` 之后还会触发 `onclose`**：两个都要处理，不要重复重连


### 5. Ping/Pong 心跳（长连接必用）

#### 5.1 为什么需要
**WebSocket 是长连接，但中间设备（NAT、防火墙、负载均衡）会悄悄断开“看起来不活跃”的连接。**
```text
客户端 ── 连接建立 ──→ 服务器
        （30 分钟没数据）
中间 NAT：这条连接太久没动静，我把它踢了
客户端/服务器：都以为还连着，实际上已经断了
```
**心跳就是定期发个“我还活着”的信号，防止中间设备踢连接，也用于检测对端是否真的活着。**

#### 5.2 两种心跳方式
**方式 1：协议层 Ping/Pong（推荐）** 
```text
客户端 ── Ping ──→ 服务器
客户端 ←─ Pong ── 服务器
```
- opcode `0x9`（Ping）和 `0xA`（Pong）
- 浏览器 API **不暴露** Ping/Pong，浏览器自动处理
- 非浏览器客户端（C++、Node.js、Python）**要自己实现**

**方式 2：应用层心跳（更常见）** 
```javascript
// 每 30 秒发一个 "ping" 文本消息
setInterval(() => {
    ws.send(JSON.stringify({ type: 'ping' }));
}, 30000);
// 收到 "pong" 就更新最后活跃时间
ws.onmessage = (e) => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'pong') {
        lastActive = Date.now();
    }
};
// 定时检查：超过 60 秒没收到 pong，认为断了，重连
setInterval(() => {
    if (Date.now() - lastActive > 60000) {
        ws.close();
    }
}, 10000);
```
**为什么应用层心跳更常见**：浏览器不让你控制 Ping/Pong，且应用层心跳能穿透所有代理。

#### 5.3 常见坑
- **不心跳**：连接被 NAT 悄悄断开，`onclose` 不触发，客户端以为还连着
- **心跳太频繁**：浪费流量和电（移动端）
- **只发心跳不检测 Pong**：发了 Ping 不代表对端活着，要检查有没有回 Pong


### 6. Mask（掩码）规则
#### 6.1 规则（必须记住）

|方向|MASK 位|说明|
|---|---|---|
|**客户端 → 服务器**|**必须为 1**|客户端发的每一帧都要掩码|
|**服务器 → 客户端**|**必须为 0**|服务器发的帧不能掩码|

违反规则：**服务器收到未掩码的客户端帧，必须关闭连接**（close code 1002）。

#### 6.2 掩码算法
```text
masked_payload[i] = payload[i] XOR masking_key[i % 4]
```
`masking_key` 是 4 字节随机数，每帧不同。
**为什么客户端要掩码**：防止恶意客户端构造“看起来像 HTTP 请求”的 WebSocket 帧，攻击中间缓存代理。

#### 6.3 常见坑
- **自己实现 WebSocket 客户端时忘了掩码**：服务器直接拒
- **用现成库时不用管**：浏览器、`websocketpp`、`libwebsockets` 都自动处理


### 7. Close 帧 + close code

#### 7.1 正常关闭流程
```text
客户端 ── Close 帧 ──→ 服务器
客户端 ←─ Close 帧 ── 服务器
（TCP 连接关闭）
```
双方都发 Close 帧，才算**正常关闭**（`wasClean = true`）。

#### 7.2 必须认识的 close code

|Code|含义|谁发的|
|---|---|---|
|**1000**|正常关闭|双方|
|**1001**|离开（页面关闭、服务器关闭）|双方|
|**1002**|协议错误|服务器|
|**1003**|收到不支持的数据类型|服务器|
|**1006**|**异常断开（没有 Close 帧）**|本地生成，不可发送|
|**1008**|策略违规（比如认证失败）|服务器|
|**1009**|消息太大|服务器|
|**1011**|服务器内部错误|服务器|

**1006 最常见**：网络断、服务器崩、被中间设备踢，都会导致 `1006`。**看到 1006 就要重连。**

#### 7.3 常见坑
- **把 1006 当正常关闭**：1006 是异常，必须重连
- **在代码里发送 1005/1006/1015**：这些是保留码，不能主动发
- **关闭时不发 Close 帧直接断 TCP**：对方会认为异常关闭


### 8. 断线重连策略（生产必用）

#### 8.1 为什么必须做
**WebSocket 是长连接，一定会断**：网络切换、WiFi 掉线、服务器重启、NAT 超时、负载均衡踢连接。
**不重连 = 用户永远收不到消息。**

#### 8.2 指数退避重连（标准做法）
```javascript
class ReconnectingWS {
    constructor(url) {
        this.url = url;
        this.retryDelay = 1000;      // 初始 1 秒
        this.maxDelay = 30000;       // 最大 30 秒
        this.connect();
    }
    connect() {
        this.ws = new WebSocket(this.url);
        this.ws.onopen = () => {
            console.log('连接成功');
            this.retryDelay = 1000;  // 重置退避
        };
        this.ws.onclose = (e) => {
            console.log('断开，', this.retryDelay, 'ms 后重连');
            setTimeout(() => this.connect(), this.retryDelay);
            // 指数退避：1s → 2s → 4s → 8s ... 最大 30s
            this.retryDelay = Math.min(this.retryDelay * 2, this.maxDelay);
        };
        this.ws.onerror = () => {};  // onclose 会跟着触发
    }
}
```

#### 8.3 重连必须处理的四件事
1. **指数退避**：别 1 秒重试一次，会把服务器打挂
2. **加随机抖动**：`delay = base * 2^n * (0.5 ~ 1.5 随机)`，避免所有客户端同时重连
3. **重连后重新订阅/认证**：连接是新的，状态要重建
4. **重连期间的消息缓冲**：断线时用户发的消息先存队列，重连后补发

####  8.4 常见坑
- **固定间隔重连**：服务器宕机时，所有客户端每秒重连一次，把服务器打死
- **重连后不重新认证**：很多服务端在握手时验证 token，重连要再带一次
- **不区分 close code**：1000（正常关闭）不该重连，1006（异常）才重连


### 9. 文本 vs 二进制消息

#### 9.1 怎么选

|类型|opcode|用途|
|---|---|---|
|**Text**|`0x1`|JSON、纯文本、日志|
|**Binary**|`0x2`|图片、音视频、protobuf、自定义二进制协议|
```javascript
ws.send('hello');                    // Text
ws.send(JSON.stringify({a: 1}));     // Text（JSON 是字符串）
ws.send(new Uint8Array([1,2,3]));    // Binary
ws.send(arrayBuffer);                // Binary
```

#### 9.2 关键规则
- **Text 必须是合法 UTF-8**：发非法 UTF-8，对方会以 1007 关闭 
- **Binary 可以是任意字节**：适合 protobuf、MessagePack、自定义协议
- **同一个连接可以混用**：发 Text 再发 Binary 没问题

#### 9.3 常见坑
- **用 Text 传二进制**：base64 编码后当文本发，体积膨胀 33%
- **Text 里塞非 UTF-8 字节**：连接被关闭，报 1007
- **以为 Text 和 Binary 是两条通道**：是同一条连接上的两种帧类型，顺序保证








# 6. 与MQTT的区别
### 1. 层次不同
```text
应用层消息协议：  MQTT
                    ↑
传输通道：        WebSocket（也可以直接 TCP）
                    ↑
传输层：          TCP
```
- **MQTT**：定义“消息怎么发、topic 怎么路由、QoS 怎么保证”——**消息语义层**
- **WebSocket**：定义“怎么在一条连接上双向传数据”——**传输通道层**

**MQTT 可以跑在 TCP 上，也可以跑在 WebSocket 上**（叫 MQTT over WebSocket）。很多云平台同时开放 1883（TCP）和 8083（WebSocket）两个端口。

## 2. 解决的问题不同

| 场景                     | 选什么                  |
| ---------------------- | -------------------- |
| 大量 IoT 设备、弱网、需要发布订阅    | MQTT                 |
| 浏览器实时聊天/推送             | WebSocket            |
| 设备端用 MQTT，浏览器端也要接同一套消息 | MQTT over WebSocket  |
| 只需要服务器推、不需要客户端发        | SSE（比 WebSocket 更简单） |
| 点对点、不需要 broker、需要全双工   | WebSocket 或裸 TCP     |

### 3. 选型建议

|场景|选什么|
|---|---|
|大量 IoT 设备、弱网、需要发布订阅|MQTT|
|浏览器实时聊天/推送|WebSocket|
|设备端用 MQTT，浏览器端也要接同一套消息|MQTT over WebSocket|
|只需要服务器推、不需要客户端发|SSE（比 WebSocket 更简单）|
|点对点、不需要 broker、需要全双工|WebSocket 或裸 TCP|






















