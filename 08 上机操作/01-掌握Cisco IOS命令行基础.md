# 掌握Cisco IOS命令行基础

## 考点（考试怎么考）
- **应用题 20 分核心**：所有配置题的第一步都是模式切换（enable → configure terminal）与结尾保存配置（write memory / copy running-config startup-config），这两步几乎每道应用题必考。
- **选择题常考**：各模式提示符的识别（`>` 用户模式、`#` 特权模式、`(config)#` 全局配置模式）；enable secret 与 enable password 的区别；exit 与 end 的区别。
- **易错点**：①`no shutdown` 忘记写，接口处于管理性关闭，配置"看起来对"但 ping 不通；②show running-config（当前生效）与 show startup-config（下次启动加载）混淆；③密码配置在全局配置模式，而 line 密码在 line 子模式。
- **考查形式**：填空式命令补全、命令纠错、根据输出判断设备状态。

## 知识点（全部知识点清单）
- IOS 的四种基本模式：用户模式（user EXEC）、特权模式（privileged EXEC）、全局配置模式、子配置模式（接口/线路/VLAN 等）
- 模式切换命令：enable、disable、configure terminal、exit、end
- 提示符识别：Switch>、Switch#、Switch(config)#、Switch(config-if)#、Switch(config-line)#、Switch(config-vlan)#
- 帮助与编辑：?（上下文帮助）、Tab（补全）、show history、方向键
- 特权密码：enable password（明文）、enable secret（MD5 加密）、service password-encryption
- 线路密码：line console 0、line vty 0 4、password、login
- hostname 设置设备名
- 常用 show 命令：show version、show running-config、show startup-config、show interfaces、show ip interface brief、show vlan brief、show ip route、show mac address-table
- 配置保存：write memory、copy running-config startup-config
- 接口基本操作：interface 类型 槽位/端口、ip address、no shutdown、shutdown、description
- 时钟设置 clock set（了解）

## 详细解释

### 1. 四种基本模式与提示符
| 模式 | 提示符 | 进入方法 | 权限 |
|------|--------|----------|------|
| 用户模式 | `Switch>` | 开机默认 | 只能查看少量信息，不能改配置 |
| 特权模式 | `Switch#` | `enable` | 可查看全部信息、执行测试与调试命令 |
| 全局配置模式 | `Switch(config)#` | `configure terminal` | 可修改全局配置 |
| 子配置模式 | `Switch(config-if)#` 等 | 全局配置模式下进入子模块 | 配置接口/线路/VLAN 等 |

### 2. 模式切换命令
```
Switch> enable                        ! 进入特权模式（输入密码 enable secret 设置的密码）
Switch# disable                       ! 退回用户模式
Switch# configure terminal            ! 进入全局配置模式
Switch(config)# interface fastethernet 0/1   ! 进入接口子模式（0/1：槽位/端口号）
Switch(config-if)# exit               ! 退回上一级（接口→全局配置）
Switch(config)# exit                  ! 全局配置→特权模式
Switch# end                           ! 从任何子模式直接回到特权模式
```
- **exit 逐级退出，end 一步回特权模式**——应用题中命令序列里混用这两个是常考细节。

### 3. 帮助机制
- 输入 `?` 显示当前模式下可用的所有命令/参数。
- 输入命令前缀 + `?` 显示以该前缀开头的命令，如 `show r?`。
- `Tab` 键自动补全命令。
- `show history` 查看历史命令（默认记录 10 条）。

### 4. 设备命名与密码（交换机/路由器通用）
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1                ! 设置设备名为 SW1，提示符变为 SW1(config)#
SW1(config)# enable password cisco          ! 设置特权密码（明文，show running-config 可见）
SW1(config)# enable secret cisco123         ! 设置加密特权密码（MD5 存储，优先于 enable password）
SW1(config)# service password-encryption    ! 对明文密码做弱加密（配置文件中 password 显示为密文）
SW1(config)# line console 0                 ! 配置控制台线路（本地终端）
SW1(config-line)# password con123
SW1(config-line)# login                     ! 启用密码验证
SW1(config-line)# exit
SW1(config)# line vty 0 4                   ! 配置远程 Telnet 线路（0~4 共 5 个虚拟终端）
SW1(config-line)# password tel123
SW1(config-line)# login
SW1(config-line)# exit
```
- 注意：**enable secret 的优先级高于 enable password**，两者同时配置时以 secret 为准；考试常考这一点。

### 5. 常用 show 命令（应用题判读基础）
```
show version                ! IOS 版本、设备型号、运行时间
show running-config         ! 当前 RAM 中生效的配置（改配置后立即反映）
show startup-config         ! NVRAM 中保存的配置（下次开机加载的）
show interfaces             ! 所有接口状态与统计（line protocol up/down 等）
show interfaces fastethernet 0/1   ! 单个接口详情
show ip interface brief     ! 接口摘要：IP 地址与状态（up/down、administratively down）
show vlan brief             ! 交换机 VLAN 与端口对应表
show mac address-table      ! MAC 地址表
show ip route               ! 路由表（C 直连、S 静态、R RIP、O OSPF）
show ip ospf neighbor       ! OSPF 邻居表
show etherchannel summary   ! EtherChannel 汇总
show port-security          ! 端口安全配置
show access-lists           ! ACL 列表与匹配计数
show ip nat translations    ! NAT 转换表
```
- 判读重点：`show ip interface brief` 中接口状态为 **administratively down** 表示被 shutdown，需执行 `no shutdown`；显示 **down** 表示物理链路（线缆/对端）问题。

### 6. 接口基本配置
```
SW1(config)# interface fastethernet 0/1     ! 进入接口
SW1(config-if)# description to-PC1          ! 接口描述（注释，可选）
SW1(config-if)# no shutdown                 ! 开启接口（默认交换机端口 up，路由器接口默认 shutdown 必须写）
SW1(config-if)# shutdown                    ! 关闭接口
```
- 路由器接口默认处于 shutdown 状态，**接口配完 IP 必须写 no shutdown**，否则接口 administratively down——应用题漏写 no shutdown 是最常见的失分点。

### 7. 配置保存（每道应用题结尾必写）
```
SW1# write memory          ! 等价于下面这条，将 running-config 保存到 startup-config
SW1# copy running-config startup-config
```
- 不保存的后果：重启后配置全部丢失（回到 startup-config 的状态）。
- 考试答案末尾的标准收尾：`write memory` 或 `copy running-config startup-config`，二选一即可。

### 8. 一个完整的"最小配置"示例（照抄模板）
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# enable secret cisco123
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0   ! 管理 IP
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1             ! 管理网关（二层交换机）
SW1(config)# exit
SW1# write memory
```

### 9. 易错提醒
- 提示符跟着 hostname 变：改完 hostname 后，后续命令的提示符要用新设备名书写。
- `show running-config` 看的是"当前生效"，`show startup-config` 看的是"开机加载"，两者不一致说明配置没保存。
- 考试作答时命令不区分大小写，但**空格与参数顺序必须正确**；每行命令的提示符要写对模式。
- console/vty 密码都要配 `login`，否则密码不生效。
