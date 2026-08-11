# 掌握ACL访问控制列表

## 考点（考试怎么考）
- **选择题**：考查 ACL 的作用（过滤数据包、控制访问、保护网络安全）；考查标准 ACL（1-99、1300-1999）与扩展 ACL（100-199、2000-2699）的区别。
- **选择题/应用题（必考）**：**通配符掩码计算**——给定 IP 范围求通配符，或给定通配符判断匹配范围；考查通配符 any/host 简写。
- **综合题/应用题（必考配置）**：给出拓扑与安全要求，写出 ACL 配置命令并**应用到接口的正确方向**（in/out）；判断某主机访问是否被允许/拒绝。
- **易错点**：
  1. **通配符掩码（反掩码）**：0 表示"必须匹配"，1 表示"任意"，与子网掩码**恰好相反**；如 255.255.255.0 → 0.0.0.255；
  2. **隐含拒绝（Implicit Deny）**：ACL 末尾自动有一条"拒绝所有"，**未匹配的流量默认被拒绝**；标准/扩展 ACL 都如此；
  3. ACL **按顺序逐条匹配，匹配即停止**（第一个匹配的条目生效），条目顺序至关重要；
  4. 标准 ACL（1-99）**只能匹配源地址**，只能基于源 IP 过滤，应**放在靠近目标**的位置（避免误伤）；扩展 ACL（100-199）可匹配**源/目的 IP、协议、端口**，应放在**靠近源**的位置（节省带宽）；
  5. 标准 ACL 应用在接口时默认匹配**源地址**；in/out 方向是**相对路由器接口**而言的；
  6. ACL 不匹配**路由器自身产生的流量**（如路由更新、telnet 管理流量需用 vty 过滤）；
  7. 通配符计算技巧：`通配符 = 255.255.255.255 − 子网掩码`；`any` = 0.0.0.0 255.255.255.255；`host x.x.x.x` = 掩码 0.0.0.0；
  8. 删除/修改 ACL：Cisco 用命名 ACL（`ip access-list extended NAME`）便于逐条删除；编号 ACL 只能整表删了重建。

## 知识点（全部知识点清单）
- ACL（访问控制列表）的概念、作用与分类
- 标准 ACL（1-99、1300-1999）：仅匹配源 IP
- 扩展 ACL（100-199、2000-2699）：匹配源/目的、协议、端口
- 通配符掩码（Wildcard Mask）的计算方法（含例题）
- 关键字 any 与 host 的用法
- ACL 的匹配顺序与隐含拒绝（Implicit Deny）
- ACL 的接口应用：in / out 方向（必考）
- 命名 ACL 与编号 ACL
- ACL 在 vty（远程登录）上的应用
- 验证命令（show access-lists、show ip access-lists）

## 详细解释

### 一、ACL 概述
**ACL（Access Control List，访问控制列表）**是路由器/防火墙上的**包过滤**机制，按规则**允许（permit）或拒绝（deny）**特定数据包，用于：
- 网络安全控制（限制非法访问）；
- 流量过滤（节省带宽）；
- 配合 NAT、QoS、路由策略使用。

**分类（编号范围必考）**：
| 类型 | 编号范围 | 匹配内容 |
|------|---------|---------|
| **标准 ACL** | **1-99**、1300-1999 | 仅**源 IP 地址** |
| **扩展 ACL** | **100-199**、2000-2699 | 源/目的 IP、协议（TCP/UDP/ICMP/IP）、**源/目的端口** |

### 二、通配符掩码（必考计算）
通配符掩码中：**0 = 该位必须与地址一致，1 = 该位任意**。计算：**通配符 = 255.255.255.255 − 子网掩码**。

**例题 1**：允许 192.168.1.0/24 网段 → 通配符 `0.0.0.255`（255.255.255.255 − 255.255.255.0）。
```
access-list 10 permit 192.168.1.0 0.0.0.255
```
**例题 2**：允许 172.16.0.0/16 → `172.16.0.0 0.0.255.255`。
**例题 3**：只允许单个主机 10.1.1.5 → `host 10.1.1.5`（等价 10.1.1.5 0.0.0.0）。
**例题 4**：允许所有 → `any`（等价 0.0.0.0 255.255.255.255）。
**例题 5（反向考查）**：通配符 `0.0.0.63` 表示后 6 位任意 → 匹配 64 个地址（如 192.168.1.0~192.168.1.63）。
**例题 6（奇数/偶数网段技巧）**：匹配 192.168.1.0、192.168.1.2、192.168.1.4…（偶数）→ `192.168.1.0 0.0.0.254`（最后 1 位任意=0，只匹配偶数）；奇数 → `192.168.1.1 0.0.0.254`。
> 技巧：**看通配符的"1"位 = 可变的位**；对比地址与目标范围，找出哪些位变化。

### 三、配置命令（必背）
**1. 标准编号 ACL**：
```
Router(config)# access-list 10 permit 192.168.1.0 0.0.0.255
Router(config)# access-list 10 deny any          ! 可省略（隐含拒绝兜底）
```
**2. 扩展编号 ACL**（格式：`access-list 编号 permit/deny 协议 源IP 通配符 [源端口] 目的IP 通配符 [目的端口]`）：
```
Router(config)# access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq www
Router(config)# access-list 100 deny icmp any 192.168.2.0 0.0.0.255 echo
Router(config)# access-list 100 permit ip any any
```
- 端口写法：`eq 80`、`gt 1024`、`lt`、`range 1000 2000`；协议关键词 tcp/udp/icmp/ip；
- 常见服务：www=80、ftp=20/21、telnet=23、smtp=25、dns=53。

**3. 应用 ACL 到接口（必考 in/out 方向）**：
```
Router(config)# interface fastEthernet 0/0
Router(config-if)# ip access-group 100 in        ! 过滤进入该接口的流量
Router(config-if)# ip access-group 100 out       ! 过滤从该接口出去的流量
```
> **方向定义**：`in` = 从接口**进入路由器**的流量；`out` = 从路由器**经接口发出**的流量。**位置原则**：标准 ACL 靠近**目的**端，扩展 ACL 靠近**源**端。

**4. 命名 ACL**（推荐，可逐条删除）：
```
Router(config)# ip access-list extended BLOCK-WEB
Router(config-ext-nacl)# deny tcp any any eq 80
Router(config-ext-nacl)# permit ip any any
Router(config-ext-nacl)# exit
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip access-group BLOCK-WEB in
```

**5. vty 远程登录限制**（防未授权 Telnet/SSH）：
```
Router(config)# access-list 15 permit 192.168.1.0 0.0.0.255
Router(config)# line vty 0 4
Router(config-line)# access-class 15 in
```

### 四、ACL 匹配流程与隐含拒绝（必考）
1. 数据包到达后，路由器**按条目从上到下**逐条比对；
2. **命中第一条**匹配的条目即执行 permit/deny，**不再继续**；
3. 所有条目都不匹配 → 被**隐含的 deny any** 拒绝。
> 因此：**必须把最具体的规则放前面**，且在末尾显式加 `permit ip any any`（若希望放行其余流量），否则默认全拒。

### 五、典型应用题（完整示例）
> 要求：R1（192.168.1.0/24 接 f0/0）到服务器 10.0.0.10（接 f0/1 的 10.0.0.0/24）只允许访问 Web（80），禁止其他；其他网段不受影响。
```
R1(config)# access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 10.0.0.10 eq 80
R1(config)# access-list 100 deny ip any host 10.0.0.10
R1(config)# access-list 100 permit ip any any
R1(config)# interface fastEthernet 0/1
R1(config-if)# ip access-group 100 in        ! 靠近源端放 f0/0 也可，但注意方向
```
> 分析：第一条放行 1.0 网段访问服务器 80 端口；第二条拒绝其他主机访问服务器；第三条放行其余流量。顺序不可颠倒（先 deny 则第一条放行失效前先被拦）。

### 六、验证命令
```
Router# show access-lists              ! 查看所有 ACL 及匹配计数
Router# show ip access-lists           ! 同上（IP ACL）
Router# show ip interface fastEthernet 0/1   ! 查看接口应用的 ACL
```

### 七、易错点总结表
| 场景 | 正确做法 |
|------|---------|
| 标准 ACL 位置 | 靠近**目的**端（避免误伤其他流量） |
| 扩展 ACL 位置 | 靠近**源**端（提前过滤省带宽） |
| 方向选择 | 按"相对接口的进出"判断，先确定数据流向 |
| 末尾放行 | 若不写 `permit ip any any`，未匹配流量默认全拒 |
| 条目顺序 | 具体在前、宽泛在后；命中即停 |

### 八、考试速记清单
- 编号：标准 1-99（源 IP），扩展 100-199（源/目的+协议+端口）。
- 通配符：0 必须匹配、1 任意；`通配符 = 255.255.255.255 − 掩码`；any / host 简写。
- 隐含拒绝：末尾 deny any；顺序匹配、命中即停。
- 应用：`ip access-group 编号 in|out`；标准近目的、扩展近源。
- 配置：`access-list 编号 permit/deny 协议 源 通配符 [eq 端口] 目的 通配符`。
- 验证：show access-lists / show ip access-lists。
