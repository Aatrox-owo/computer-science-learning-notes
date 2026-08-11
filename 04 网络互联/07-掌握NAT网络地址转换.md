# 掌握NAT网络地址转换

## 考点（考试怎么考）
- **选择题**：考查 NAT 的作用（解决 IPv4 地址短缺、隐藏内部网络、内外网隔离）；考查私有地址范围（10.0.0.0/8、172.16.0.0/12、192.168.0.0/16）。
- **选择题/综合题**：考查三种 NAT 类型——**静态 NAT（一对一）**、**动态 NAT（多对多地址池）**、**PAT/NAPT（端口多路复用，多对一）**；判断给定配置属于哪种。
- **综合题/应用题（必考配置）**：写出静态 NAT、动态 NAT、PAT（overload）的配置命令；考查 `ip nat inside/outside` 接口标记；考查 NAT 转换表解读。
- **易错点**：
  1. **PAT（端口多路复用）用"IP 地址 + 端口号"区分内部主机**，多个内网主机共用一个公网 IP；动态 NAT 是一对一占用公网地址池（不用端口区分）；
  2. 静态 NAT 用于**内网服务器对外提供服务**（如 Web/邮件服务器），必须**内外双向映射**（`ip nat inside source static 内网IP 公网IP`）；
  3. **必须标记接口方向**：连接内网的接口 `ip nat inside`，连接外网的接口 `ip nat outside`——漏配则 NAT 不生效（必考坑）；
  4. NAT 转换表：`show ip nat translations`；清除 `clear ip nat translation *`；
  5. NAT 对应用的影响：**穿越 NAT 的 FTP（主动模式）、VoIP（SIP/H.323）等携带 IP/端口的应用会失败**，需 ALG（应用层网关）或特殊处理；
  6. NAT 不改变内网主机之间的通信（同网段直通不经过 NAT）；
  7. 动态 NAT 地址池耗尽时，新会话**丢弃**（PAT 无此问题，端口多可复用）；
  8. 默认路由/静态路由与 NAT 配合：外网回程流量需有路由到公网 IP（通常是边界路由器直连地址）。

## 知识点（全部知识点清单）
- NAT 的概念、产生背景（IPv4 地址枯竭）与作用
- 私有 IP 地址（RFC 1918）范围（必背）
- NAT 的三种类型：静态 NAT、动态 NAT、PAT（NAPT/端口多路复用）
- NAT 的转换过程与转换表
- 接口 inside/outside 标记
- 静态 NAT 配置命令
- 动态 NAT 配置命令（地址池 ip nat pool）
- PAT 配置命令（ip nat inside source list ... interface ... overload）
- NAT 对应用（FTP/VoIP）的影响与 ALG
- NAT 的优缺点与考试常见分析题
- 验证命令（show ip nat translations、show ip nat statistics）

## 详细解释

### 一、NAT 概述
**NAT（Network Address Translation，网络地址转换）**把**私有 IP 地址**转换为**公网 IP 地址**（反之亦然），主要目的：
1. **缓解 IPv4 地址短缺**：内网大量私有地址共享少量公网地址；
2. **隐藏内部网络结构**：外部看不到内网真实地址，提升安全性；
3. 便于网络迁移与 ISP 变更（内部地址不变）。

**私有地址（RFC 1918，必背）**：
| 地址块 | 范围 | 数量 |
|--------|------|------|
| **10.0.0.0/8** | 10.0.0.0 ~ 10.255.255.255 | 1 个 A 类 |
| **172.16.0.0/12** | 172.16.0.0 ~ 172.31.255.255 | 16 个 B 类 |
| **192.168.0.0/16** | 192.168.0.0 ~ 192.168.255.255 | 256 个 C 类 |
> 私有地址**不能在公网路由**，必须经 NAT 才能访问 Internet。

### 二、三种 NAT 类型（必考对比）
| 类型 | 映射关系 | 公网地址占用 | 适用场景 |
|------|---------|-------------|---------|
| **静态 NAT** | **一对一**（固定映射） | 1 个内网 IP 独占 1 个公网 IP | 内网服务器对外提供服务 |
| **动态 NAT** | **多对多**（从地址池临时分配） | 1 个内网 IP 同时占用 1 个池中地址 | 内网主动访问外网，地址池充足 |
| **PAT（NAPT/端口复用）** | **多对一**（按端口区分） | 多个内网 IP 共用 1 个公网 IP（或 1 个接口地址） | 家庭/企业上网（最常用） |

**PAT 原理**：NAT 设备将"内网 IP:内网端口"映射为"公网 IP:新端口"，用**源端口号**区分不同的内网主机，转换表记录三元组（内网地址:端口 ↔ 公网地址:端口）。一个公网 IP 理论可支持约 6 万多个并发连接。

### 三、NAT 转换过程
1. 内网主机发送数据包（源=私有 IP）→ 到达路由器 inside 接口；
2. 路由器查 NAT 表：有映射则转换，无映射则按规则创建（静态/动态/PAT）；
3. 转换**源地址（出方向）或目的地址（入方向）**，同时**重算校验和**（IP/TCP/UDP）；
4. 转发到 outside 接口；
5. 回程流量到达 outside 接口 → 查转换表还原为内网地址 → 从 inside 转发给主机。

### 四、配置命令（必背，三类全写）

**1. 静态 NAT（服务器对外发布）**：
```
Router(config)# ip nat inside source static 192.168.1.10 202.100.1.10
Router(config)# interface fastEthernet 0/0          ! 内网口
Router(config-if)# ip nat inside
Router(config-if)# interface fastEthernet 0/1       ! 外网口
Router(config-if)# ip nat outside
```
- 效果：外网访问 202.100.1.10 时被转发到内网 192.168.1.10（Web 服务器）；
- 静态映射同时支持内网→外网和外网→内网双向。

**2. 动态 NAT（地址池）**：
```
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255   ! 定义哪些内网地址可转换
Router(config)# ip nat pool NAT-POOL 202.100.1.20 202.100.1.30 netmask 255.255.255.0
Router(config)# ip nat inside source list 1 pool NAT-POOL
Router(config)# interface fastEthernet 0/0
Router(config-if)# ip nat inside
Router(config-if)# interface fastEthernet 0/1
Router(config-if)# ip nat outside
```
- 内网 192.168.1.0/24 的主机访问外网时，从池中动态分配一个公网地址；**同一时间占用数 = 池中地址数**，耗尽后新会话被丢弃。

**3. PAT（端口复用，最常考）**：
```
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255
Router(config)# ip nat inside source list 1 interface fastEthernet 0/1 overload
Router(config)# interface fastEthernet 0/0
Router(config-if)# ip nat inside
Router(config-if)# interface fastEthernet 0/1
Router(config-if)# ip nat outside
```
- `overload` 关键词启用**端口复用**，直接使用外网接口的公网 IP（也可用池地址 + overload）；
- 多个内网主机共用一个公网 IP，端口不同即可同时上网——**这就是家用路由器的上网原理**。

**4. 验证命令**：
```
Router# show ip nat translations          ! 查看转换表
Router# show ip nat statistics            ! 查看转换统计（命中/未命中）
Router# clear ip nat translation *        ! 清除所有动态转换
```

### 五、NAT 对应用的影响（重点分析题）
NAT 只改写 IP 头与端口，若**应用层报文里也携带 IP/端口**，则转换后对端无法正确连接：
- **FTP 主动模式**：服务器在控制连接中告诉客户端"数据连接用我的 IP:20"，该地址若被 NAT 转换则数据连接失败 → 需 **FTP 的 ALG** 或被动模式；
- **VoIP（SIP/H.323）**：SDP 消息中携带 IP 与 RTP 端口 → 需 ALG 或 STUN/TURN；
- 其他：ICMP、DNS 响应长度（NAT 需处理分片）等。
> 考试结论：**NAT 只对应用层不含地址信息的协议透明；FTP/VoIP 等需 ALG 支持**。

### 六、NAT 优缺点（简答/分析题素材）
- **优点**：节省公网地址；隐藏内网；便于地址规划与 ISP 切换；
- **缺点**：破坏端到端透明性（外部不能主动访问内网，除非静态映射）；增加转发延迟与设备负载；部分应用不兼容；**故障排查复杂**（转换表问题）。

### 七、典型应用题模板
> 场景：公司内网 192.168.1.0/24 经路由器 R 出口（公网接口 f0/1 = 202.100.1.1）上网；内部 Web 服务器 192.168.1.10 需对外提供 80 端口服务。
```
! 上网：PAT
R(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R(config)# ip nat inside source list 1 interface fastEthernet 0/1 overload
! 服务器：静态 NAT
R(config)# ip nat inside source static tcp 192.168.1.10 80 202.100.1.1 80
! 接口标记
R(config)# interface fastEthernet 0/0
R(config-if)# ip nat inside
R(config-if)# interface fastEthernet 0/1
R(config-if)# ip nat outside
```
> 答案要点：PAT 用 overload 复用接口地址；静态映射给服务器；**inside/outside 不能漏**。

### 八、考试速记清单
- 私有地址：10/8、172.16/12、192.168/16。
- 静态 NAT：一对一（服务器）；动态 NAT：地址池一对一；PAT：overload 端口复用多对一。
- 命令：`ip nat inside source static 内 公`；`ip nat pool 名 起 止 netmask 掩码` + `list 编号 pool 名`；`ip nat inside source list 编号 interface 接口 overload`。
- 接口：inside/outside 必须标记，漏配不生效。
- 验证：show ip nat translations / statistics。
- NAT 影响：FTP/VoIP 需 ALG；只改 IP 头不改应用层。
