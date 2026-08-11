# 掌握VLAN划分与配置

## 考点（考试怎么考）
- **选择题**：考查 VLAN 的作用（分割广播域、增强安全、简化管理）；考查 802.1Q 帧标记（Tag）的位置与长度（4 字节，含 2 字节 TPID + 2 字节 TCI，其中 VID 12 位，取值范围 0~4095，可用 1~4094）。
- **综合题/应用题（必考）**：给出拓扑与 IP 规划，要求写出 Access/Trunk 端口配置命令；判断哪些端口属于同一 VLAN、VLAN 间能否通信；计算 802.1Q 帧长变化。
- **选择题**：考查 Access 端口与 Trunk 端口的区别（Access 只属于一个 VLAN 且不带 Tag；Trunk 承载多个 VLAN、默认允许所有 VLAN、native VLAN 不打 Tag）。
- **易错点**：
  1. VLAN 1 是默认 VLAN，不可删除；Trunk 的 native VLAN 默认也是 VLAN 1，帧不打 Tag；
  2. 802.1Q 在**源 MAC 之后插入** 4 字节标记，最大帧长从 1518 变为 **1522 字节**；
  3. 两台交换机 Trunk 相连时，两端必须使用**相同的封装**（Cisco 专有 ISL 或标准 802.1Q），现默认 802.1Q；
  4. 同一 VLAN 内的主机才能二层互通；**VLAN 间通信必须经过三层设备**（路由器/三层交换机）；
  5. 创建 VLAN 后必须进入 VLAN 数据库（`vlan database` 或全局 `vlan 10` 命令），端口默认都在 VLAN 1；
  6. 单臂路由（Router-on-a-Stick）中，路由器物理口要**划分子接口**并封装 802.1Q。

## 知识点（全部知识点清单）
- VLAN 的定义与作用（分割广播域、安全性、灵活性）
- VLAN 的划分方式（基于端口、基于 MAC、基于协议、基于 IP 子网）
- 802.1Q 帧标记格式（TPID、TCI、VID、PRI）
- Access 端口（接入端口）特性
- Trunk 端口（中继端口）特性与 native VLAN
- VLAN 间路由：单臂路由（子接口 + 802.1Q 封装）
- 三层交换机 VLAN 间路由（SVI 接口）
- Cisco IOS 交换机 VLAN 配置命令（创建 VLAN、划分端口、配置 Trunk）
- VLAN 中继协议 VTP（可选了解）

## 详细解释

### 一、VLAN 的概念与作用
VLAN（Virtual LAN，虚拟局域网）是在**物理网络**上划分出的**逻辑上相互独立**的局域网。它的本质是**在交换机上按端口/规则把广播域切小**。
- **主要作用**：
  1. **分割广播域**：广播帧只在同 VLAN 内传播，抑制广播风暴；
  2. **提高安全性**：不同 VLAN 默认不能直接二层互通，隔离敏感业务；
  3. **简化网络管理**：用户可按部门/业务逻辑分组，不受物理位置限制；
  4. **提高网络性能**：缩小广播范围，减少带宽浪费。
- 每个 VLAN 是一个独立的广播域，也是独立的**二层子网**；VLAN 间通信需三层设备路由。

### 二、VLAN 的划分方式
| 划分方式 | 依据 | 特点 |
|---------|------|------|
| **基于端口（最常用）** | 交换机端口 | 配置简单，但用户迁移需改配置 |
| 基于 MAC 地址 | 网卡 MAC | 用户可自由移动，但维护量大 |
| 基于协议 | 上层协议类型（IP/IPX） | 较少使用 |
| 基于 IP 子网 | 源 IP 地址/子网 | 按逻辑网段划分 |

### 三、802.1Q 帧标记（必考）
802.1Q（Dot1Q）是 IEEE 标准，用于在以太网帧中携带 VLAN 标识，使帧在 Trunk 链路上能区分所属 VLAN。
- **插入位置**：源 MAC 地址之后、类型/长度字段之前，共 **4 字节**：
  - **TPID（Tag Protocol Identifier，2 字节）**：固定值 `0x8100`，标识这是 802.1Q 标记帧；
  - **TCI（Tag Control Information，2 字节）**：包含优先级 PRI（3 位）、CFI/DEI（1 位）、**VID（VLAN ID，12 位）**。
- **VID 范围**：0~4095，其中 **0 和 4095 保留**，实际可用 **1~4094**。
- **帧长变化**：加 Tag 后最大帧长 = 1518 + 4 = **1522 字节**。
- 发送端打 Tag（标记）、接收端剥 Tag（去标记）由交换机自动完成，主机一般看不到 Tag（Access 链路无 Tag）。

### 四、Access 端口与 Trunk 端口（必考对比）
| 特性 | Access 端口 | Trunk 端口 |
|------|-------------|-----------|
| 用途 | 连接**终端设备**（PC、服务器、打印机） | 连接**交换机之间**、交换机与路由器/服务器 |
| 所属 VLAN | 仅属于 **1 个** VLAN | 可同时承载**多个** VLAN 流量 |
| 帧标记 | 出方向**剥掉 Tag**，入方向打上端口 PVID | 除 native VLAN 外，帧**带 Tag** 传输 |
| 默认情况 | PVID = VLAN 1 | native VLAN = VLAN 1（不打 Tag） |
| 配置命令 | `switchport mode access` + `switchport access vlan N` | `switchport mode trunk` |
| 允许列表 | 无 | 默认允许所有 VLAN，可用 `switchport trunk allowed vlan` 限制 |

> 关键理解：**Access 端口收发的是不打 Tag 的标准以太网帧**（普通主机不识别 802.1Q 标记）；**Trunk 端口在交换机间传递带 Tag 的帧**，接收方根据 Tag 把帧送入对应 VLAN。

### 五、VLAN 间路由（必考）
同一 VLAN 内二层直通，**不同 VLAN 间必须经三层设备路由**。两种实现：
1. **单臂路由（Router-on-a-Stick）**：路由器一个物理口连接交换机 Trunk 口，物理口上划分**多个子接口（Subinterface）**，每个子接口绑定一个 VLAN 并封装 802.1Q，作为该 VLAN 的网关。
2. **三层交换机 SVI**：在三层交换机上为每个 VLAN 创建**虚拟接口（SVI，interface vlan N）**配置 IP 作为网关，启用 IP 路由后即可硬件转发 VLAN 间流量（一次路由多次交换）。

### 六、Cisco IOS 配置命令（必背）
**1. 创建 VLAN 并命名**（全局配置模式）：
```
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config-vlan)# exit
```
（早期 IOS 也可用 `vlan database` → `vlan 10 name Sales` → `apply`）

**2. 配置 Access 端口**：
```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

**3. 配置 Trunk 端口**：
```
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk encapsulation dot1q   ! 思科2960等自动，部分型号需指定
Switch(config-if)# switchport trunk allowed vlan 10,20,30 ! 可选：只允许指定 VLAN
Switch(config-if)# switchport trunk native vlan 99        ! 可选：修改 native VLAN
```

**4. 单臂路由配置（路由器侧）**：
```
Router(config)# interface fastEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface fastEthernet 0/0.10          ! 子接口
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit
Router(config)# interface fastEthernet 0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
```

**5. 三层交换机 SVI 配置**：
```
Switch(config)# ip routing                          ! 启用三层路由
Switch(config)# interface vlan 10
Switch(config-if)# ip address 192.168.10.1 255.255.255.0
Switch(config-if)# no shutdown
```

### 七、验证命令
- `show vlan brief`：查看 VLAN 与端口对应关系；
- `show interfaces trunk`：查看 Trunk 状态与允许的 VLAN 列表；
- `show interfaces fastEthernet 0/1 switchport`：查看端口模式与 PVID。

### 八、VTP（了解即可）
VTP（VLAN Trunking Protocol，思科专有）用于在 Trunk 链路上**自动同步 VLAN 信息**。服务器/客户端/透明三种模式。考试偶考概念：透明模式只转发不学习；域（domain）名必须一致。实际部署多用 VTP 透明或不用。

### 九、典型综合题模板
> 题目：交换机 S1 的 f0/1、f0/2 属 VLAN 10（192.168.10.0/24），f0/3、f0/4 属 VLAN 20（192.168.20.0/24），g0/1 与路由器相连做单臂路由。
> 答案要点：f0/1~f0/4 配 access + 对应 vlan；g0/1 配 trunk；路由器 f0/0 划 f0/0.10、f0/0.20 子接口封装 dot1q 并配 IP；PC 网关分别设为 192.168.10.1 / 192.168.20.1。
