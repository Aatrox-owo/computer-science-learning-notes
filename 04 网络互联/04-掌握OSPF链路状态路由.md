# 掌握OSPF链路状态路由

## 考点（考试怎么考）
- **选择题**：考查 OSPF 的基本特性（链路状态协议、IP 协议号 89、度量=开销 Cost=10⁸/带宽、无跳数限制、支持 VLSM/CIDR、触发更新+周期性刷新 30 分钟）；考查与 RIP 的本质区别。
- **选择题**：考查区域划分（骨干区域 Area 0、区域间路由、ABR/ASBR）；考查 DR/BDR 选举（优先级、Router ID 规则）；考查邻居状态机。
- **综合题/应用题（必考配置）**：给出拓扑，要求写 OSPF 配置命令（`router ospf 进程号`、`network 网段 通配符 area 0`、`router-id`）；判断 DR/BDR；分析邻居建立过程。
- **易错点**：
  1. OSPF 是**链路状态（Link State）**协议：每台路由器计算全网拓扑，用 **SPF（Dijkstra）算法**算最短路径树——**无环路**、收敛快；
  2. 直接运行在 **IP 之上（协议号 89）**，不经过 TCP/UDP；组播地址 **224.0.0.5（全部 OSPF 路由器）、224.0.0.6（DR/BDR）**；
  3. `network` 命令中掩码用**通配符（反掩码）**：255.255.255.0 → 0.0.0.255，易错点；
  4. **Cost = 10⁸ / 带宽(bps)**：10M=10、100M=1、1G=1（取整，1G 以上仍为 1）；路径开销 = 沿途 Cost 之和；
  5. **Router ID 选举**：优先手工配置 → 最大 loopback IP → 最大活动物理接口 IP；
  6. **DR/BDR**：广播型多路访问网络（以太网）中选举；DR 与所有路由器建立 FULL 邻接，非 DR 之间只到 2-Way；DR/BDR 不抢占；
  7. **邻居建立过程**：Down → Init → 2-Way → ExStart → Exchange → Loading → Full（必考）；
  8. Hello 默认 10 秒（广播网），Dead 40 秒；区域 0 是骨干，所有非骨干区域必须与 0 直接相连。

## 知识点（全部知识点清单）
- OSPF（Open Shortest Path First）概述：链路状态协议、IGP、协议号 89、组播地址
- 链路状态算法与 SPF（Dijkstra）计算
- OSPF 与 RIP 的对比
- Cost 度量计算（10⁸/带宽）
- 区域（Area）划分与骨干区域 Area 0、ABR、ASBR
- 路由器类型：内部路由器、ABR、ASBR、骨干路由器
- Router ID 选举规则
- 邻居发现：Hello 报文、邻居状态机（Down→Init→2-Way→ExStart→Exchange→Loading→Full）
- DR/BDR 选举机制与作用（减少邻接数量）
- LSA 类型与链路状态数据库（LSDB）同步
- OSPF 配置命令（router ospf、network area、router-id、被动接口）
- 验证命令（show ip ospf neighbor、show ip route ospf、show ip ospf database）

## 详细解释

### 一、OSPF 概述
**OSPF（Open Shortest Path First，开放最短路径优先）**是**链路状态（Link-State）**类**内部网关协议（IGP）**，广泛用于大中型企业网。
- 直接运行在 **IP 层**，**协议号 89**；
- 组播更新：**224.0.0.5**（所有 OSPF 路由器）、**224.0.0.6**（DR/BDR）；
- 度量：**开销 Cost**（与带宽相关），无跳数限制，支持 **VLSM/CIDR**、支持等价路径负载均衡；
- **收敛快、无环路**：每台路由器收集全网链路状态，用 **SPF 算法**自行计算最短路径树。

**OSPF vs RIP**：
| 对比项 | RIP | OSPF |
|--------|-----|------|
| 类型 | 距离向量 | **链路状态** |
| 度量 | 跳数（≤15） | 开销 Cost（10⁸/带宽） |
| 算法 | Bellman-Ford | **SPF（Dijkstra）** |
| 传输 | UDP 520 | **IP 协议号 89** |
| 更新 | 30s 整表广播/组播 | 触发更新 + 30 分钟周期刷新（只发变化的 LSA） |
| 环路 | 可能（需防环机制） | **天然无环**（全网拓扑计算） |
| 规模 | 小 | 大（可划分区域） |

### 二、链路状态算法与 SPF 计算
1. **发现邻居**：通过 **Hello 报文**（默认 10s 一次，Dead 间隔 40s）发现并维持邻居；
2. **泛洪 LSA**：每台路由器产生描述自身链路的 **LSA（链路状态通告）**，**泛洪**给全网（区域内）；
3. **构建 LSDB**：所有路由器形成**一致的链路状态数据库（LSDB）**，即全网拓扑图；
4. **SPF 计算**：每台路由器以自己为根，用 **Dijkstra 算法**计算到所有网络的最短路径树，装入路由表。
> 记忆：**Hello 找邻居 → LSA 报链路 → LSDB 画全网 → SPF 算最短**。

### 三、区域（Area）与路由器类型（必考）
- **区域**：把大网络划分成多个 Area（用 32 位数字或 IP 形式表示），**区域内**泛洪 LSA，**区域间**只交换**汇总信息（Type 3 LSA）**，大幅减少开销；
- **骨干区域 = Area 0**：所有其他区域必须**直接连接 Area 0**，区域间路由经骨干转发；
- **路由器类型**：
  | 类型 | 位置 | 作用 |
  |------|------|------|
  | 内部路由器 | 区域内 | 只在本区域泛洪/计算 |
  | **ABR（区域边界路由器）** | 连接 Area 0 与其他区域 | 生成区域间汇总 LSA |
  | **ASBR（自治系统边界路由器）** | 连接外部 AS（引入外部路由，如重分发静态/默认路由） | 生成 Type 5 外部 LSA |
  | 骨干路由器 | 至少一个接口在 Area 0 | —— |

### 四、Router ID 与 DR/BDR 选举
**Router ID**（标识路由器的 32 位值）选举顺序：
1. **手工配置** `router-id`（最高优先级）；
2. 最大的 **loopback 接口 IP**；
3. 最大的活动**物理接口 IP**。
> 考试重点：**手工 > loopback > 物理口**。

**DR/BDR 选举**（广播型多路访问网络，如以太网）：
- 目的：避免 N 台路由器两两建邻（N(N-1)/2 个邻接），只与 **DR/BDR** 建立 FULL 邻接，**非 DR 之间保持 2-Way**，减少 LSA 泛洪与开销；
- 选举依据：**DR 优先级（默认 1，0 表示不参与）→ 最大 Router ID**；
- **DR 不抢占**：新路由器加入不会取代现有 DR/BDR（除非重启）；
- 224.0.0.6 用于 DR/BDR 之间交换。

### 五、邻居状态机（必考，完整过程）
| 状态 | 含义 |
|------|------|
| **Down** | 未收到任何 Hello |
| **Init** | 收到对方 Hello，但对方 Hello 中**没有自己的 Router ID** |
| **2-Way** | 双方 Hello 中**互相看到对方**（双向通信建立）→ 选举 DR/BDR |
| **ExStart** | 协商主从关系（Master/Slave）与初始 DD 序列号 |
| **Exchange** | 交换 **DD（数据库描述）报文**，列出 LSDB 摘要 |
| **Loading** | 根据 DD 摘要向对方请求缺失的 LSA（**LSR/LSU/LSAck**），加载链路状态 |
| **Full** | **邻接关系建立完成**，LSDB 完全同步，开始 SPF 计算 |
> 记忆口诀：**"Down 到 Init 听到你，2-Way 你见我也见；ExStart 排大小，Exchange 报摘要，Loading 补齐货，Full 齐活算路径"**。
- 考试常问：广播网络中两台非 DR 路由器之间停留在 **2-Way**；与 DR/BDR 之间达到 **Full**。

### 六、Cost 计算（必考）
- 接口开销：**Cost = 10⁸ / 接口带宽(bps)**，取整数：
  | 带宽 | Cost |
  |------|------|
  | 10 Mbps | 10 |
  | 100 Mbps | 1 |
  | 1 Gbps | 1（1000 万→1，取整后仍为 1） |
- 路径开销 = 沿途所有出接口 Cost 之和；SPF 选**开销最小**的路径，可负载均衡（默认最多 4 条等价路径）。

### 七、OSPF 配置命令（必背）
```
Router(config)# router ospf 1                    ! 1 = 进程号（本地有效）
Router(config-router)# router-id 1.1.1.1         ! 建议手工指定
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0    ! 反掩码 + 区域
Router(config-router)# network 10.0.0.0 0.255.255.255 area 0
Router(config-router)# passive-interface fastEthernet 0/0      ! 终端网段不发 Hello
```
**要点**：
- `network 网络号 通配符掩码 area 区域号`——**通配符 = 255.255.255.255 − 子网掩码**（255.255.255.0 → 0.0.0.255）；
- 只宣告**直连网段**；进程号不要求全网一致，但 **area 号必须一致**才能建邻；
- 每台路由器配完后，`show ip ospf neighbor` 看到 Full 即建立成功。

**验证命令**：
```
Router# show ip ospf neighbor              ! 查看邻居状态（Full/2-Way 等）
Router# show ip route ospf                 ! 查看 OSPF 路由（O 开头，[110/x]）
Router# show ip ospf interface             ! 查看接口 Cost、Hello/Dead 间隔、DR/BDR
Router# show ip ospf database              ! 查看 LSDB
```

### 八、典型应用题模板
> 拓扑：R1、R2 通过以太网互联（192.168.12.0/30，Area 0），R1 还连 192.168.1.0/24（Area 0 终端网段）。
```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# network 192.168.12.0 0.0.0.3 area 0
R2(config)# router ospf 1
R2(config-router)# router-id 2.2.2.2
R2(config-router)# network 192.168.12.0 0.0.0.3 area 0
```
> 答案要点：R1、R2 的互联段必须同区域（Area 0）；通配符 0.0.0.3 对应 /30；两端 area 一致才能 Full。

### 九、考试速记清单
- OSPF：链路状态、IP 89、组播 224.0.0.5/224.0.0.6、Cost=10⁸/带宽、无环、收敛快。
- Area 0 骨干；ABR 连区域、ASBR 连外部；Router ID：手工>loopback>物理口。
- 邻居状态：Down→Init→2-Way→ExStart→Exchange→Loading→Full。
- DR/BDR：优先级→Router ID；DR 不抢占；非 DR 之间 2-Way。
- 配置：router ospf 进程号 → network 网段 反掩码 area 0；验证 show ip ospf neighbor。
