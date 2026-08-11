# ACL与NAT配置实战

## 考点（考试怎么考）
- **应用题核心**：标准 ACL（1~99）与扩展 ACL（100~199）的编写与接口应用（ip access-group）、静态 NAT / 动态 NAT / PAT（overload）配置、验证命令。
- **选择题常考**：ACL 编号范围、通配符（any/host）、隐含拒绝规则、ACL 放置位置原则；NAT 的优缺点、静态 NAT 与 PAT 的区别。
- **易错点**：①ACL 从上到下匹配，**隐含拒绝（deny any）在最后**，允许规则必须写在前面；②扩展 ACL 参数顺序：协议 源 目的 端口；③NAT 接口必须标 inside/outside，方向反了转换不生效；④PAT 的 overload 关键字不能漏。
- **考查形式**：应用题"写出满足要求的 ACL/NAT 配置"+ 综合题判读 access-lists 输出。

## 知识点（全部知识点清单）
- ACL 的作用与分类：标准 ACL、扩展 ACL、命名 ACL
- 编号范围：标准 1~99（及 1300~1999）、扩展 100~199（及 2000~2699）
- 标准 ACL：只基于**源 IP** 过滤
- 扩展 ACL：基于源/目的 IP、协议（tcp/udp/icmp/ip）、端口过滤
- 常用端口关键字：www(80)、ftp(21)、telnet(23)、smtp(25)、dns(53)、pop3(110)
- 通配符写法：`any`、`host 1.2.3.4`、`0.0.0.0 255.255.255.255`、反掩码计算
- 隐含拒绝 deny any 与 ACL 匹配顺序原则
- ACL 放置位置：标准 ACL 靠近**目的端**，扩展 ACL 靠近**源端**
- 接口应用：ip access-group 编号 in/out
- 命名 ACL：ip access-list extended 名称（了解）
- NAT 的概念与作用（私网地址↔公网地址转换，节省公网 IP、隐藏内网）
- 私有地址范围：10.0.0.0/8、172.16.0.0/12、192.168.0.0/16
- 静态 NAT（一对一）、动态 NAT（地址池）、PAT（端口复用，多对一）
- 接口标记：ip nat inside / ip nat outside
- NAT 配置命令：ip nat inside source static、ip nat pool、ip nat inside source list、overload
- 验证命令：show access-lists、show ip nat translations、show ip nat statistics、clear ip nat translation *、ping
- 完整配置案例（标准 ACL + 扩展 ACL + 静态 NAT + PAT）

## 详细解释

### 1. ACL 概念与分类
ACL（Access Control List，访问控制列表）是一系列 permit/deny 规则的集合，路由器按**从上到下**的顺序逐条匹配数据包，命中即执行（不再向下匹配）。用途：流量过滤、NAT 匹配对象、QoS 分类等。
- **标准 ACL**：编号 1~99，只检查**源 IP 地址**。
- **扩展 ACL**：编号 100~199，可检查源/目的 IP、协议（tcp/udp/icmp/ip）、源/目的端口、标志位等，更精细。
- **命名 ACL**：用名称代替编号（`ip access-list extended NAME`），考试以编号 ACL 为主。

### 2. 通配符掩码
- `any` = 所有地址（等价 0.0.0.0 255.255.255.255）。
- `host 192.168.1.10` = 单台主机（等价 192.168.1.10 0.0.0.0）。
- 网段写法：`192.168.1.0 0.0.0.255`（反掩码 = 255.255.255.255 − 子网掩码）。

### 3. 标准 ACL 配置示例
需求：只允许 192.168.1.0/24 网段访问 R1 的 f0/1 出口（其余拒绝）。
```
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# access-list 1 deny any                 ! 可省略（隐含拒绝），写上更清晰
R1(config)# interface fastethernet 0/1
R1(config-if)# ip access-group 1 out               ! 出方向应用
R1(config-if)# exit
```
- 如果要求"禁止主机 192.168.1.100 访问，其余允许"，注意顺序：
```
R1(config)# access-list 1 deny host 192.168.1.100
R1(config)# access-list 1 permit any               ! 必须显式放行其他
```
- 方向选择：**out** = 过滤从路由器该接口**发出**的流量；**in** = 过滤从该接口**进入**的流量。方向选错 ACL 不生效。

### 4. 扩展 ACL 配置示例
需求 1：禁止 VLAN 10（192.168.10.0/24）的主机访问 Web 服务器 10.1.1.1 的 80 端口，其余流量放行。
```
R1(config)# access-list 100 deny tcp 192.168.10.0 0.0.0.255 host 10.1.1.1 eq 80
R1(config)# access-list 100 permit ip any any
R1(config)# interface fastethernet 0/0
R1(config-if)# ip access-group 100 in
R1(config-if)# exit
```
需求 2：只允许 192.168.1.0/24 网段的主机通过 telnet（23）登录服务器 10.1.1.2，其余入站拒绝。
```
R1(config)# access-list 101 permit tcp 192.168.1.0 0.0.0.255 host 10.1.1.2 eq 23
R1(config)# interface fastethernet 0/0
R1(config-if)# ip access-group 101 in
R1(config-if)# exit
```
- 扩展 ACL 参数顺序固定：`access-list 编号 permit/deny 协议 源[端口] 目的[端口]`。源端口用 `eq` 修饰时写在源之后（如 `tcp 192.168.1.0 0.0.0.255 eq 80 host 10.1.1.1` 表示源端口 80，注意含义）。
- 常用端口：www=80、ftp=21、telnet=23、smtp=25、dns=53、pop3=110。
- 放置原则：**标准 ACL 尽量靠近目的端**（因为只认源地址，放太近会误伤路径上的其他流量）；**扩展 ACL 尽量靠近源端**（尽早丢弃，节省带宽）。

### 5. 验证 ACL
```
R1# show access-lists            ! 查看规则与匹配计数（计数增长说明被该规则匹配）
R1# show ip interface            ! 查看接口上应用的 ACL
R1# show access-lists 100        ! 查看指定编号
```

### 6. NAT 概念
NAT（Network Address Translation）将**私有 IP**（10.0.0.0/8、172.16.0.0/12、192.168.0.0/16）与**公网 IP** 相互转换。作用：缓解公网 IP 枯竭、隐藏内网结构、增强安全性。
- **静态 NAT**：一个私网地址固定映射一个公网地址（一对一），用于对外提供服务的服务器。
- **动态 NAT**：私网地址从公网**地址池**中动态获取映射（仍是一对一，池中地址用完则后续主机无法转换）。
- **PAT（端口复用/NAPT）**：多个私网主机共用一个公网地址，靠**端口号**区分会话（多对一），即 overload，是家用路由器上网的方式。

### 7. NAT 配置案例（完整）
拓扑：R1 f0/0 接内网 192.168.1.0/24，f0/1 接外网（公网地址 200.1.1.1/24）；Web 服务器 192.168.1.10 对外提供服务。
```
! ===== R1 基础配置 =====
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface fastethernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# ip nat inside                 ! 标记为内网接口
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface fastethernet 0/1
R1(config-if)# ip address 200.1.1.1 255.255.255.0
R1(config-if)# ip nat outside                ! 标记为外网接口
R1(config-if)# no shutdown
R1(config-if)# exit

! ===== 静态 NAT：Web 服务器一对一映射 =====
R1(config)# ip nat inside source static 192.168.1.10 200.1.1.10

! ===== PAT：内网所有主机共享 200.1.1.1 上网 =====
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255   ! 用 ACL 圈定需要转换的内网地址
R1(config)# ip nat inside source list 1 interface fastethernet 0/1 overload

R1(config)# exit
R1# write memory
```
动态 NAT（地址池）写法（了解）：
```
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# ip nat pool MYPOOL 200.1.1.20 200.1.1.30 netmask 255.255.255.0
R1(config)# ip nat inside source list 1 pool MYPOOL        ! 无 overload：一对一
```

### 8. NAT 验证
```
R1# show ip nat translations     ! 查看转换表（Inside local / Inside global / Outside local / Outside global）
R1# show ip nat statistics       ! 查看转换统计（Total translations、池使用情况）
R1# clear ip nat translation *   ! 清除所有动态转换
```
- 转换表判读：`Inside local`（私网源地址）→ `Inside global`（转换后的公网地址）。PAT 转换条目中会看到多个内网地址映射到同一公网地址、端口不同。
- 排错：内网能上网外网不通→先查 f0/0 是否 `ip nat inside`、f0/1 是否 `ip nat outside`，再查 ACL 是否圈住了内网网段；外网访问 Web 服务器不通→查静态 NAT 与服务器的网关（服务器网关必须是 R1 的 192.168.1.1）。

### 9. 完整案例：ACL + NAT 组合（应用题常见题型）
需求：①允许内网 192.168.1.0/24 上网（PAT）；②禁止内网访问外部 Web（80 端口）；③Web 服务器 192.168.1.10 做静态 NAT 对外发布。
```
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255        ! 供 NAT 使用
R1(config)# access-list 100 deny tcp 192.168.1.0 0.0.0.255 any eq 80
R1(config)# access-list 100 permit ip any any
R1(config)# interface fastethernet 0/1
R1(config-if)# ip access-group 100 out                        ! 出外网方向过滤
R1(config-if)# exit
R1(config)# ip nat inside source static 192.168.1.10 200.1.1.10
R1(config)# ip nat inside source list 1 interface fastethernet 0/1 overload
```

### 10. 易错提醒
- ACL 规则**顺序即优先级**，permit 必须放在 deny 之前，否则被前面的 deny 先命中；隐含拒绝在最后。
- 扩展 ACL 里"禁止访问 80 端口"写 `eq 80`，位置在目的地址之后。
- NAT 转换的是**源地址**方向（内→外）；静态 NAT 的配置写在内网源地址→公网地址。
- PAT 漏写 `overload` 就退化成动态 NAT（一对一），内网多台主机将无法同时上网。
- 应用题中 NAT 与 ACL 共用编号时（如都用 1），两个用途不冲突，但要看清题目给的是哪个需求。
