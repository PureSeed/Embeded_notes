# 1.订阅发布模型：
```
发布者 ──publish──→ [Broker] ──deliver──→ 订阅者
                      │
                      ├── 保存 topic 和订阅关系
                      ├── 匹配 topic
                      └── 转发消息
```
**① 发布者和订阅者互不知道对方**
```text
温度传感器：publish("home/room1/temp", 25.5)
手机 App：  subscribe("home/room1/temp")
传感器不知道 App 存在，App 不知道传感器存在
```
**这是解耦的核心。** 新增 100 个订阅者，传感器代码一行不改。

**② Broker 是唯一的中枢**
- 所有客户端只连 Broker，不互连
- Broker 挂了，整个系统瘫了（所以要集群/高可用）
- Broker 负责：连接管理、topic 匹配、消息转发、会话存储、QoS 保证

**③ 消息是“即发即忘”的（默认）**
发布者 `publish` 后，消息交给 Broker 就完事了。**发布者不关心谁收到、有没有收到**（除非用 QoS 1/2 确认）。

---

# 2 Topic 设计 + 通配符
**① Topic 是层级结构，用 `/` 分隔**
```text
home/room1/temperature
home/room1/humidity
home/room2/temperature
factory/line1/machine3/status
```
**建议从一般到具体**，像文件路径一样。

**② 两个通配符**

| 通配符 | 含义                   | 例子                                                                                                          |
| --- | -------------------- | ----------------------------------------------------------------------------------------------------------- |
| `+` | 匹配**一层**（可以放在任意层）    | **`home/+/temperature`**   <br>匹配 `home/room1/temperature`、`home/room2/temperature`...  <br>能收到home里所有设备的温度 |
| `#` | 匹配**后面所有层**（只能放最后一层） | `home/#`  <br>匹配`home/room1/temp`、`home/room1/humidity` `home/room2/...`<br>能收到整个home里的所有消息                 |

```text
sensor/+/temp        ✅ 匹配 sensor/1001/temp
sensor/#/temp        ❌ 非法，# 必须在最后
sensor/1001/#        ✅ 匹配 sensor/1001 下所有
```

**③ 通配符只能用于订阅，不能用于发布**
```text
subscribe("home/+/temp")   ✅ 可以订阅
publish("home/+/temp", 25) ❌ 不能往带通配符的 topic 发布
```

**④ 以 `$` 开头的 topic 是系统保留的**
```text
$SYS/broker/clients/connected   ← Broker 自己发布的状态
$share/group/topic              ← 共享订阅（5.0 / 部分 3.1.1 实现）
```
**客户端不能往 `$` 开头的 topic 发布**（一般被 Broker 拒绝）。

**⑤ Topic 区分大小写，不需要预先创建**
```text
Home/Room1/Temp  ≠  home/room1/temp
发消息时 topic 自动存在，没有“创建 topic”这一步。
```

**Topic 设计最佳实践** 
```text
<业务域>/<设备类型>/<设备ID>/<数据项>
home/light/1001/state
home/sensor/2001/temperature
factory/plc/line1/status
```
**原则**：
- 层级不要超过 5~6 层
- 设备 ID 放固定位置，方便 `+` 通配
- 不要把动态数据塞进 topic（比如 `sensor/1001/temp/25.5`），数据放 payload
- 设计时就想好“谁会怎么订阅”，反向验证 topic 结构

---

# 3 QoS 0/1/2
QoS 决定“消息可不可靠”。**面试必问，实战必选。**

| QoS   | 名称            | 语义   | 保证          |
| ----- | ------------- | ---- | ----------- |
| **0** | At most once  | 最多一次 | 可能丢，不会重     |
| **1** | At least once | 至少一次 | 不会丢，**可能重** |
| **2** | Exactly once  | 恰好一次 | 不丢不重        |

- **QoS 0**：投出去就不管了，可能丢，不会重复。
- **QoS 1**：要求回执。没收到回执就重发，**可能对方收到两条**。
- **QoS 2**：寄挂号信 + 收件人去重。保证对方**只处理一次**，但握手流程最长。

**握手流程**
```text
QoS 0：PUBLISH ──────────────────────────→
        （发完就完）

QoS 1：PUBLISH ──────────────────────────→
        ←────────────────────── PUBACK
        （收到 PUBACK 才算完，没收到就重发）

QoS 2：PUBLISH ──────────────────────────→
        ←────────────────────── PUBREC
        PUBREL ──────────────────────────→
        ←────────────────────── PUBCOMP
        （四次握手，保证不重）
```

**怎么选**

| 场景          | 选 QoS | 理由                |
| ----------- | ----- | ----------------- |
| 温度/湿度周期上报   | **0** | 丢一两个无所谓，下个周期还有    |
| 设备状态变化      | **1** | 不能丢，重复可接受（状态是幂等的） |
| 控制指令（开灯/关灯） | **1** | 不能丢，重复执行开灯也无害     |
| 告警通知        | **1** | 不能丢，重复告警可接受       |
| 支付/计费/扣款    | **2** | 不能丢也不能重           |

**核心判断**：
> **消息丢了会怎样？重复了会怎样？**
> - 丢了无所谓 → QoS 0
> - 丢了不行，重复能忍（幂等）→ QoS 1
> - 丢了不行，重复也不行 → QoS 2

----

# 4 连接参数
客户端连接 Broker 时，这几个参数决定了**行为**。
**① ClientID（客户端标识）**
```text
ClientID = "device-1001"   // 每个客户端唯一
```
规则：
- **必须唯一**。两个客户端用同一个 ClientID 连接，**后连的会把先连的踢下线**（这是 MQTT 规范行为）
- 空 ClientID：Broker 自动分配（但 Clean Session 必须为 true）
- 长度：3.1.1 建议 1~23 字节，5.0 放宽
**实战**：用设备唯一标识（MAC、UUID、序列号）当 ClientID，不要用随机数（否则重连后会话对不上）。

**② Clean Session（清理会话）—— 最重要**
这是**新手最容易懵**的参数。

| Clean Session | 行为                                                            |
| ------------- | ------------------------------------------------------------- |
| **true**（清理）  | 每次连接都是全新会话。断线后 Broker **丢弃**订阅关系和未送达消息。重连后要重新订阅。              |
| **false**（保持） | Broker **保留**会话：订阅关系、QoS 1/2 未确认消息、离线期间的新消息（QoS 1/2）。重连后自动恢复。 |

```text
Clean Session = true：
  连接 → 订阅 → 断线 → Broker 清空一切 → 重连 → 要重新订阅
Clean Session = false：
  连接 → 订阅 → 断线 → Broker 保留订阅和离线消息 → 重连 → 自动恢复，还能收到离线期间的消息
```
**怎么选**：
- 临时客户端（调试、一次性任务）→ `true`  
- 长期设备、需要收离线消息 → `false`
- **注意**：`false` 会占 Broker 资源（会话存储），设备多了要评估

**③ Keep Alive（心跳间隔）**
```text
Keep Alive = 60   // 秒
```
- 客户端承诺“至少每 60 秒发一次消息（包括 PINGREQ）”
- Broker 如果 **1.5 × Keep Alive** 没收到任何包，认为客户端死了，断开连接、触发遗嘱消息
- 客户端可以主动发 `PINGREQ` 保活，Broker 回 `PINGRESP`
**怎么选**：
- 太短：频繁心跳，耗电、耗流量（对电池设备不友好）
- 太长：断线检测慢，遗嘱消息延迟触发
- 经验值：**30~120 秒**。移动网络/NB-IoT 可以更长（比如 300 秒），但要确认 Broker 支持
**常见坑**：Keep Alive 设得比 NAT 超时还长，连接被中间设备悄悄断开，客户端还以为连着。

**④ 其他连接参数**

| 参数                  | 作用                |
| ------------------- | ----------------- |
| Username / Password | 认证                |
| Will（遗嘱）            | 见 P1              |
| Protocol Version    | 3.1 / 3.1.1 / 5.0 |

-----

# 5 保留消息 Retained（状态类场景必用）
**解决什么问题?**
**新订阅者订阅后，只能收到“之后”的消息，收不到“当前状态”。**
```text
温度传感器每 10 秒发一次
手机 App 刚启动，订阅 home/room1/temp
→ 要等最多 10 秒才能收到第一条
→ 这 10 秒内不知道当前温度
```

**Retained 怎么解决** 
发布时设置 `retain = true`：
```text
publish("home/room1/temp", 25.5, retain=true)
```
Broker 会**保存这个 topic 的最后一条 retained 消息**。任何新订阅者一订阅，**立刻收到这条消息**。
```text
新 App 订阅 home/room1/temp
→ 立刻收到 25.5（不用等下一个周期）
```
**关键规则** 
- 每个 topic **只保留最后一条** retained 消息（新的覆盖旧的）
- 发一条 **空 payload + retain=true**，可以**删除** retained 消息
- retained 消息**不占离线会话**，它是 Broker 全局保存的

**典型用法** 

| 场景              | 用法                             |
| --------------- | ------------------------------ |
| 设备状态（开/关、在线/离线） | 状态变化时 retain=true，新订阅者立刻知道当前状态 |
| 配置下发            | 配置 retain，新设备上线立刻拿到最新配置        |
| 传感器最新值          | 每次上报 retain，新订阅者立刻有值           |

**常见坑** 
- **高频数据不要 retain**：温度每秒变，retain 没意义还占 Broker 内存
- **以为 retain 是“存历史”**：只存**最后一条**，不是历史消息
- **忘记删 retained**：设备下线了，retained 还是“在线”，新订阅者被误导。下线时要发空 payload 清除

----

# 6 遗嘱消息 Will（设备监控必用）
**解决什么问题:** 
**设备异常断线（断电、网络断、崩溃）时，怎么通知别人？**
设备正常断线可以自己发“我下线了”，但**异常断线发不了**。

**Will 怎么解决:** 
连接时预先登记“遗嘱”：
```text
CONNECT 时带上：
  Will Topic   = "device/1001/status"
  Will Payload = "offline"
  Will QoS     = 1
  Will Retain  = true
```
**只有异常断线时**，Broker 才替设备发这条遗嘱：
```text
设备异常断线 → Broker 检测到（Keep Alive 超时）
             → Broker 往 device/1001/status 发 "offline"
             → 所有订阅者收到告警
```
**正常断线**（客户端主动发 DISCONNECT）**不触发**遗嘱。

**典型用法:**
```text
在线状态：连接时发 retained "online"，遗嘱设 "offline" + retain
→ 设备在线时，新订阅者看到 "online"
→ 设备掉线，Broker 自动发 "offline"，订阅者立刻知道
```
这是 **IoT 设备在线状态**的标准做法，几乎每个 IoT 项目都用。

**常见坑:** 
- **遗嘱 + Retain 一起用**：推荐组合，新订阅者能立刻知道状态
- **以为正常断线也触发**：不会，正常 DISCONNECT 不触发遗嘱（这是设计，避免误报）
- **Keep Alive 太长导致遗嘱延迟**：设备死了要等 1.5 × Keep Alive 才触发，监控场景 Keep Alive 别设太大

--------

**MQTT 的 20% 核心：发布/订阅 + Broker（世界观）、Topic + 通配符（路由）、QoS 0/1/2（可靠性）、ClientID/Clean Session/Keep Alive（连接行为）、Retained（当前状态）、Will（异常告警）。




































































