# VLAN与Trunk配置实战

## 考点（考试怎么考）
- **应用题最经典题型**：多交换机 VLAN 划分 + Trunk 互联 + **单臂路由**实现 VLAN 间通信，要求写出完整配置或补全空缺命令。
- **综合题可能**：给出拓扑与部分配置，要求补全交换机 VLAN 命令、Trunk 命令、路由器子接口命令，并写出验证命令。
- **易错点**：①子接口必须 `encapsulation dot1q 编号` 且编号与 VLAN 号对应；②物理接口只做 `no shutdown` 不配 IP，IP 配在子接口上；③交换机 Trunk 与路由器子接口的 VLAN 编号必须一致；④VLAN 间 ping 不通时先查二层（VLAN/Trunk）再查三层（子接口 IP/路由）。
- **考查形式**：应用题 20 分中的高频题型，命令要能默写。

## 知识点（全部知识点清单）
- 单臂路由（Router-on-a-Stick）的原理：一条 Trunk 链路承载多个 VLAN，路由器子接口终结各 VLAN 网关
- VLAN 间通信的两种实现：单臂路由（路由器子接口）与三层交换机 SVI
- 实验拓扑说明（2 台交换机 + 1 台路由器 + 多台 PC）
- 交换机基础配置：hostname、管理 IP
- 交换机创建 VLAN 与端口划分（access）
- 交换机间 Trunk 配置（switchport mode trunk、allowed vlan）
- 路由器物理接口 no shutdown
- 路由器子接口：interface fastethernet 0/0.10、encapsulation dot1q 10、ip address
- 子接口与 native VLAN 的处理（VLAN 1 不打标签）
- 三层交换机 SVI 方式对比（interface vlan 10 + ip routing）
- 连通性验证：ping 跨 VLAN、show vlan brief、show interfaces trunk、show ip route、show ip interface brief
- 完整配置案例（两台交换机 + 路由器，可直接照抄）

## 详细解释

### 1. 单臂路由原理
二层交换机内不同 VLAN 之间是二层隔离的，必须经**三层设备**转发才能互通。单臂路由的做法：路由器的一个物理接口通过 Trunk 链路接到交换机，在物理接口上创建**子接口**（如 fastethernet 0/0.10、0/0.20），每个子接口用 `encapsulation dot1q` 指定对应的 VLAN 号，并配置该 VLAN 的网关 IP。路由器收到带 802.1Q 标签的帧后，按 VLAN 交给对应子接口处理并路由到其他子接口——"一条手臂"同时充当多个 VLAN 的网关。

### 2. 实验拓扑（本案例）
```
        VLAN10: 192.168.10.0/24  (网关 .1)
        VLAN20: 192.168.20.0/24  (网关 .1)
                     R1 (路由器)
                      |  f0/0  Trunk
                  SW1 f0/23
                 /         \
        f0/24 Trunk    f0/24 Trunk
            /              \
          SW2              （SW2 与 SW1 对称）
   f0/1→VLAN10   f0/2→VLAN20
   PC-A: 192.168.10.10/24 网关 192.168.10.1
   PC-B: 192.168.20.10/24 网关 192.168.20.1
```

### 3. 交换机配置（SW1）
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# vlan 10
SW1(config-vlan)# name Sales
SW1(config-vlan)# exit
SW1(config)# vlan 20
SW1(config-vlan)# name Technical
SW1(config-vlan)# exit
! --- 划分端口 ---
SW1(config)# interface fastethernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# exit
SW1(config)# interface fastethernet 0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# exit
! --- 上联路由器的 Trunk ---
SW1(config)# interface fastethernet 0/23
SW1(config-if)# switchport mode trunk
SW1(config-if)# exit
! --- 级联到 SW2 的 Trunk ---
SW1(config)# interface fastethernet 0/24
SW1(config-if)# switchport mode trunk
SW1(config-if)# exit
! --- 管理 IP ---
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
SW1(config)# exit
SW1# write memory
```

### 4. 交换机配置（SW2）
与 SW1 完全对称：hostname SW2、创建 VLAN 10/20、f0/1 划入 VLAN 10、f0/2 划入 VLAN 20、f0/24 设 trunk、管理 IP 192.168.1.3、网关 192.168.1.1。

### 5. 路由器单臂路由配置（R1）
```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface fastethernet 0/0          ! 物理接口：只开启，不配 IP
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface fastethernet 0/0.10       ! 子接口：VLAN 10 的网关
R1(config-subif)# encapsulation dot1q 10        ! 封装 802.1Q，标记 VLAN 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config-subif)# exit
R1(config)# interface fastethernet 0/0.20       ! 子接口：VLAN 20 的网关
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
R1(config-subif)# exit
R1(config)# exit
R1# show ip interface brief                     ! 验证子接口 up/up
R1# show ip route                               ! 两个子接口网段互为直连路由
R1# write memory
```
- 子接口编号（.10/.20）与 VLAN 号可以不同，但 **encapsulation dot1q 后面的编号必须等于 VLAN 号**，且要匹配交换机上 trunk 允许的 VLAN。
- 若交换机上 native VLAN 不是 VLAN 1，对应子接口上要写 `encapsulation dot1q N native`（考试极少考，默认 VLAN 1）。

### 6. 三层交换机 SVI 方式（对比，了解）
三层交换机可直接在交换机上做 VLAN 间路由，不需要路由器：
```
SW1(config)# ip routing                          ! 开启三层交换机的路由功能
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.10.1 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# interface vlan 20
SW1(config-if)# ip address 192.168.20.1 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```
（注：考试主流题型是路由器单臂路由，SVI 做了解即可。）

### 7. 验证与排错（应用题常要求写出验证命令）
- **PC 侧**：
  - `ping 192.168.10.1`（本 VLAN 网关）——不通查二层（端口所属 VLAN、线缆）。
  - `ping 192.168.20.1`（另一 VLAN 网关）——通则说明单臂路由正常。
  - `ping 192.168.20.10`（另一 VLAN 的 PC）——通则 VLAN 间通信完全打通。
- **交换机侧**：
  - `show vlan brief`：确认端口在正确的 VLAN。
  - `show interfaces trunk`：确认 trunk 状态与 allowed VLAN。
  - `show mac address-table`：确认 MAC 学习正常。
- **路由器侧**：
  - `show ip interface brief`：子接口 up/up。
  - `show ip route`：两个网段的直连路由都在。
- **排错顺序**：同 VLAN ping 不通→查 VLAN 划分与 Trunk（二层）；跨 VLAN ping 不通→查子接口封装、网关 IP、PC 网关配置（三层）。

### 8. 完整配置清单速览（考试默写骨架）
```
! SW1/SW2
vlan 10 / vlan 20                    ! 全局配置模式
interface fastethernet 0/1
  switchport mode access
  switchport access vlan 10
interface fastethernet 0/24
  switchport mode trunk
interface vlan 1
  ip address 192.168.1.2 255.255.255.0
  no shutdown
ip default-gateway 192.168.1.1
! R1
interface fastethernet 0/0
  no shutdown
interface fastethernet 0/0.10
  encapsulation dot1q 10
  ip address 192.168.10.1 255.255.255.0
interface fastethernet 0/0.20
  encapsulation dot1q 20
  ip address 192.168.20.1 255.255.255.0
! 结尾
write memory
```

### 9. 易错提醒
- 子接口上**不能**配 `no shutdown`（子接口随物理接口，物理接口 no shutdown 即可）；也有版本支持但考试按"物理接口 no shutdown"作答。
- `encapsulation dot1q` 是**子接口模式**命令，写错模式是应用题常见失分点。
- PC 的网关必须指向路由器子接口 IP（如 192.168.10.1），不是交换机管理 IP。
- Trunk 链路两端 VLAN 号必须一致；不同交换机上同一 VLAN 号代表同一个广播域。
