# 理解BGP边界网关协议

## 考点（考试怎么考）
- **选择题**：考查 BGP 的定位（**外部网关协议 EGP、路径向量协议**，运行在 AS 之间，基于 **TCP 179 端口**）；考查 eBGP 与 iBGP 的区别。
- **选择题**：考查 **AS（自治系统）**概念与 AS 号（16 位/32 位）；考查 BGP 的四种报文（OPEN、KEEPALIVE、UPDATE、NOTIFICATION）；考查路径属性（AS-Path、Next-Hop、Local-Pref、MED）。
- **选择题/综合题**：给 AS-Path 判断环路（AS 号重复出现即环路）；判断 BGP 选路原则（Local-Pref 高优先、AS-Path 短优先等）。
- **易错点**：
  1. BGP 是**路径向量（Path Vector）**协议，不是链路状态也不是纯距离向量；它通告"**可达网络 + 完整 AS 路径**"；
  2. BGP 运行在 **TCP 之上（端口 179）**，是**应用层**路由协议（可靠传输，增量更新，不周期整表刷新）；
  3. **eBGP**：不同 AS 之间的邻居（AD=20，默认多跳为 1 跳，TTL=1）；**iBGP**：同一 AS 内部的路由器之间（AD=200）；
  4. **iBGP 水平分割**：从 iBGP 邻居学到的路由**不再通告给其他 iBGP 邻居**（需全互联或路由反射器/联盟）；
  5. AS-Path 是防环关键：**收到的路由中若包含自己的 AS 号则丢弃**；
  6. 下一跳（Next-Hop）在 eBGP 中为对端接口 IP，在 iBGP 通告时**默认不改变**（可能不可达，需 IGP 可达或修改）；
  7. BGP 度量不使用跳数/开销，而是**多种路径属性**综合选路；BGP 用于**运营商/大型企业**之间的路由，不用于企业内部（内部用 IGP：RIP/OSPF）。

## 知识点（全部知识点清单）
- 自治系统（AS）的概念与 AS 号
- 内部网关协议（IGP）与外部网关协议（EGP）的划分
- BGP 的定位：路径向量协议、基于 TCP 179、增量更新
- eBGP 与 iBGP 的区别（邻居关系、管理距离、AD 值 20/200）
- BGP 四种报文：OPEN、KEEPALIVE、UPDATE、NOTIFICATION
- BGP 邻居状态机（Idle→Connect→Active→OpenSent→OpenConfirm→Established）
- BGP 路径属性：AS-Path、Next-Hop、Local-Pref、MED、Origin
- BGP 选路原则（部分）：Local-Pref → AS-Path 长度 → Origin → MED 等
- AS-Path 防环机制（含自己的 AS 号则丢弃）
- iBGP 水平分割与路由反射器（RR）/联盟
- BGP 配置命令（router bgp、neighbor remote-as、network）
- 验证命令（show ip bgp、show ip bgp summary）

## 详细解释

### 一、AS 与路由协议体系
- **自治系统（AS，Autonomous System）**：由**同一管理机构**管理、使用**统一路由策略**的一组网络集合。全球 AS 号由 IANA/RIR 分配（16 位，1~64511 可用，64512~65535 为私有；现支持 32 位 ASN）。
- **IGP（内部网关协议）**：AS 内部使用——RIP、OSPF、IS-IS、EIGRP；
- **EGP（外部网关协议）**：AS 之间使用——**BGP（当前唯一实际使用的 EGP）**。
> 定位一句话：**"OSPF 管家里（AS 内），BGP 管全球（AS 间）"**。BGP 的诞生是为 Internet 骨干设计的，策略丰富、可扩展，但收敛慢。

### 二、BGP 的基本特性
- **路径向量协议**：UPDATE 报文通告"目的网络 + 到达该网络的**完整 AS-Path**（经过哪些 AS）+ 其他属性"；
- **传输**：运行在 **TCP 179** 端口之上（可靠性由 TCP 保证，无需自身确认机制），邻居建立需先建 TCP 连接；
- **更新方式**：**增量更新 + 触发更新**（只在路由变化时发送变化部分），不周期整表刷新；
- 保持连接：**KEEPALIVE 报文**默认 **60 秒**发送一次，180 秒超时（Hold time）；
- 管理距离：eBGP = **20**，iBGP = **200**。

### 三、eBGP 与 iBGP（必考对比）
| 对比项 | eBGP | iBGP |
|--------|------|------|
| 邻居关系 | **不同 AS** 之间 | **同一 AS** 内部 |
| 管理距离 | 20 | 200 |
| 默认 TTL | 1（只允许直连） | 255（可多跳） |
| 下一跳处理 | 通常改为对端接口 IP | **默认不修改**（需 IGP 保证可达） |
| 学到路由再通告 | 可通告给 iBGP 和 eBGP 邻居 | **不再通告给其他 iBGP 邻居**（水平分割） |
| 使用场景 | AS 边界路由器之间 | AS 内部 BGP 路由器之间 |
> **iBGP 水平分割**意味着 AS 内所有运行 iBGP 的路由器需**全网状（full-mesh）**连接才能互通路由——规模大时用**路由反射器（RR）**或**联盟（Confederation）**解决。

### 四、BGP 报文与状态机
**四种报文**：
| 报文 | 作用 |
|------|------|
| **OPEN** | 建立邻居关系：携带 AS 号、Router ID、Hold time、能力（支持 MP-BGP 等） |
| **KEEPALIVE** | 维持邻居存活（默认 60s），也用于确认 OPEN |
| **UPDATE** | 通告/撤销路由：携带 NLRI（网络层可达信息）与路径属性 |
| **NOTIFICATION** | 出错时关闭连接（如 AS 号不匹配） |

**邻居状态机**：**Idle → Connect → Active → OpenSent → OpenConfirm → Established**
- Idle：初始；TCP 连接建立后进入 Connect；
- Active：TCP 连接失败重试（Connect/Active 间反复属于正常）；
- OpenSent：已发 OPEN，等待对方 OPEN；
- OpenConfirm：收到对方 OPEN 并核对参数（AS 号、Router ID 等）；
- **Established**：邻居建立成功，开始交换 UPDATE。
> 考试常问：**AS 号不匹配会在 OpenConfirm 阶段失败**，发送 NOTIFICATION。

### 五、路径属性（必考）
| 属性 | 作用 | 选路方向 |
|------|------|---------|
| **AS-Path** | 记录经过的 AS 序列（如 100 200 300），**防环 + 选路** | 越短越优 |
| **Next-Hop** | 下一跳 IP | 必须可达 |
| **Local-Pref（本地优先级）** | 影响**本 AS 出口**选路（仅本地有效） | **越大越优**（默认 100） |
| **MED（多出口区分度）** | 影响**对方 AS** 如何进入本 AS（发给 eBGP 邻居） | **越小越优** |
| Origin | 路由来源（IGP/EGP/Incomplete） | IGP 优于 EGP 优于 Incomplete |

**简化选路顺序（考试够用）**：Local-Pref 大 → AS-Path 短 → Origin（IGP 优先）→ MED 小 → eBGP 优先于 iBGP → Router ID 小。
**AS-Path 防环**：收到 UPDATE 时检查 AS-Path，**若其中包含本 AS 号，说明路由绕了一圈回来了，直接丢弃**——这是 BGP 防环的根本机制。

### 六、BGP 配置命令（了解即可，掌握格式）
```
Router(config)# router bgp 100                      ! 本机 AS 号 = 100
Router(config-router)# neighbor 203.0.113.1 remote-as 200   ! 指定 eBGP 邻居及其 AS
Router(config-router)# neighbor 10.0.0.2 remote-as 100     ! 指定 iBGP 邻居（同 AS）
Router(config-router)# network 192.168.0.0 mask 255.255.255.0   ! 通告本 AS 内部网络
Router(config-router)# neighbor 203.0.113.1 next-hop-self      ! 可选：eBGP 学到的路由经 iBGP 通告时改下一跳
Router(config-router)# no synchronization                     ! 老 IOS 关闭同步
```
**要点**：
- `remote-as` 与**本机 AS 号相同**的是 iBGP 邻居，不同的是 eBGP 邻居；
- `network` 通告的网络**必须存在于路由表**（IGP 或直连可达），且要写 mask；
- eBGP 邻居一般**直连**（TTL=1），多跳需 `ebgp-multihop`。

**验证命令**：
```
Router# show ip bgp summary          ! 邻居状态（Established 即正常）
Router# show ip bgp                  ! 查看 BGP 表（含 AS-Path）
Router# show ip route bgp            ! 查看注入路由表的 BGP 路由
Router# debug ip bgp updates         ! 排错
```

### 七、BGP 的典型考题场景
1. **环路判断**：UPDATE 中 AS-Path = "300 200 100"，本 AS = 100 → 丢弃（环路）；
2. **AS-Path 比较**：到达同一网络两条路径 AS-Path 分别为 "200 400" 与 "200 300 400" → 选短的 "200 400"；
3. **eBGP/iBGP 判断**：AS 100 内两台路由器建立 BGP 邻居（remote-as 100）→ iBGP（AD=200）；AS 100 与 AS 200 边界路由器之间 → eBGP（AD=20）；
4. **选路原则排序**：Local-Pref（100 默认，越大越好）→ AS-Path 短 → Origin → MED 小。

### 八、考试速记清单
- BGP：EGP、路径向量、**TCP 179**、增量更新、无周期整表刷新。
- eBGP AD=20、iBGP AD=200；KEEPALIVE 60s / Hold 180s。
- 四种报文：OPEN / KEEPALIVE / UPDATE / NOTIFICATION；状态到 Established 即建邻。
- 防环：AS-Path 含本 AS 号即丢；选路：Local-Pref 大→AS-Path 短→Origin→MED 小。
- iBGP 水平分割：iBGP 学到的路由不再通告 iBGP（全互联/RR 解决）。
- 配置：router bgp AS号 → neighbor IP remote-as AS号 → network ... mask ...
