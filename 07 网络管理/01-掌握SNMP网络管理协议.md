# 掌握SNMP网络管理协议

## 考点（考试怎么考）
- **选择题高频**：SNMP 的体系结构（管理站、代理、MIB、管理协议四大要素）；UDP 端口 161/162 的归属（161 是代理监听端口，162 是管理站接收 trap 的端口）；v1/v2c/v3 的安全差异；get/set/trap 三类操作由谁发出。
- **综合题可能**：给出一个网络管理场景或报文片段，判断是 GetRequest 还是 Trap、由管理站还是代理发出。
- **易错点**：①trap 是代理**主动**发给管理站的，不是管理站查询的结果；②v3 的三种安全级别（noAuthNoPriv / authNoPriv / authPriv）与认证算法（MD5/SHA）、加密算法（DES）的对应关系；③MIB-2 的组数（10 组）与 OID 前缀 1.3.6.1.2.1。
- **考查形式**：几乎全部为选择题，偶尔在综合题中以填空形式出现；不会考 Cisco 命令。

## 知识点（全部知识点清单）
- 网络管理的五大基本功能（配置管理、故障管理、计费管理、性能管理、安全管理）
- SNMP 在 TCP/IP 协议栈中的位置：应用层协议，传输层使用 UDP
- SNMP 管理模型的四要素：管理站（NMS）、管理代理（Agent）、管理信息库（MIB）、网络管理协议
- SMI（管理信息结构）：MIB 的定义规范，ASN.1 语法
- MIB-2 及其 10 个管理组（system、interfaces、at、ip、icmp、tcp、udp、egp、transmission、snmp）
- OID（对象标识符）与对象命名树结构
- SNMPv1 的 5 种 PDU：GetRequest、GetNextRequest、SetRequest、GetResponse、Trap
- SNMPv2 新增：GetBulkRequest、InformRequest
- SNMPv3 报文类型（8 种，含 Report）
- 团体名（community）机制：public（只读）/ private（读写）
- SNMPv1 与 SNMPv2c 的差异、SNMPv2 的三种变体（v2/v2c/v2u）
- SNMPv3 安全机制：USM（用户安全模型）与 VACM（视图访问控制模型）
- SNMPv3 三种安全级别与认证/加密算法（HMAC-MD5、HMAC-SHA、CBC-DES）
- 端口分配：代理 UDP 161，管理站接收 Trap 的 UDP 162

## 详细解释

### 1. 网络管理的基本功能
国际标准化组织（ISO）在 OSI 管理框架中定义了五大管理功能域：
- **配置管理**：识别、定义、监控和修改网络设备的配置，如 IP 地址、VLAN、路由等。
- **故障管理**：检测、隔离、排除网络故障，是网络管理中最基本的功能。
- **计费管理**：统计网络资源使用情况，实现费用分摊与计费。
- **性能管理**：收集网络性能数据（吞吐量、利用率、延迟等），进行分析与优化。
- **安全管理**：保证网络资源不被非法访问，包括身份认证、访问控制、加密、审计。

### 2. SNMP 在协议栈中的位置
SNMP（Simple Network Management Protocol，简单网络管理协议）是 IETF 制定的基于 TCP/IP 的网络管理协议，工作在**应用层**，传输层使用 **UDP**（因为网络管理报文短小、要求实时、且不希望因 TCP 重传阻塞管理通道）。

### 3. SNMP 管理模型四要素
- **管理站（NMS，Network Management Station）**：运行网络管理程序的计算机，是管理活动的发起者，向代理发送查询/设置请求，接收 trap 告警。
- **管理代理（Agent）**：运行在被管设备（路由器、交换机、服务器等）上的进程，负责响应管理站的请求、维护本地 MIB、主动发送 trap。
- **管理信息库（MIB）**：被管对象（变量）的集合，采用树形结构组织，是管理站与代理之间交互的数据基础。
- **网络管理协议（SNMP）**：规定管理站与代理之间的报文格式与交互规则。

### 4. SMI 与 ASN.1
SMI（Structure of Management Information，管理信息结构）是 MIB 的定义规范，规定了：被管对象的命名方法（OID）、数据类型（ASN.1 定义的 Integer、Octet String、Object Identifier 等）、编码方式（BER，基本编码规则）。SMI 本身不定义具体对象，只定义"如何定义对象"。

### 5. MIB-2 的 10 个管理组
MIB-2 是第二代标准 MIB，共 **10 个组**：
| 组名 | 编号 | 内容 |
|------|------|------|
| system | 1 | 系统信息（名称、运行时间、描述） |
| interfaces | 2 | 网络接口信息 |
| at | 3 | 地址转换表（地址映射） |
| ip | 4 | IP 协议信息（路由表、收发统计） |
| icmp | 5 | ICMP 报文统计 |
| tcp | 6 | TCP 连接信息与统计 |
| udp | 7 | UDP 统计 |
| egp | 8 | 外部网关协议信息 |
| transmission | 10 | 传输介质相关（如以太网） |
| snmp | 11 | SNMP 自身的统计 |

注意：组号 9 空缺。考试常考"MIB-2 共有 10 个组"及各组的含义。

### 6. OID 与对象命名树
OID（Object Identifier）用一串整数表示对象在命名树中的位置，如 **1.3.6.1.2.1** 对应 iso(1).org(3).dod(6).internet(1).mgmt(2).mib-2(1)。例如系统描述对象 sysDescr 的 OID 为 1.3.6.1.2.1.1.1，其实例为 1.3.6.1.2.1.1.1.0。

### 7. SNMPv1 的报文操作
SNMPv1 定义 5 种 PDU：
- **GetRequest**：管理站→代理，读取某个对象的值。
- **GetNextRequest**：管理站→代理，读取命名树中下一个对象的值（用于遍历表）。
- **SetRequest**：管理站→代理，设置（修改）对象的值。
- **GetResponse**：代理→管理站，对请求的应答（含错误状态）。
- **Trap**：代理→管理站，**主动**报告异常事件（如接口 down、冷启动）。Trap 是唯一的代理主动行为，且不需要应答。

### 8. SNMPv2 的改进
- 新增 **GetBulkRequest**：一次取回一批数据（批量读取，提高效率，尤其适合取大表）。
- 新增 **InformRequest**：管理站之间互相通知事件（trap 需要应答，inform 需要确认）。
- 错误处理更完善；支持更丰富的数据类型。
- SNMPv2 有三个变体：SNMPv2（基于 party 的原始版，未推广）、**SNMPv2c**（基于团体名，实用并广泛部署）、SNMPv2u（基于用户）。

### 9. 团体名（community）
v1 和 v2c 通过**团体名**做简单的"明文口令"式认证：报文中携带团体名字符串，代理校验后决定是否响应。约定：团体名 **public** 通常只读，**private** 可读写。安全性弱——团体名明文传输，易被窃听，故需要 v3。

### 10. SNMPv3 的安全机制
SNMPv3 在保留 v2 报文功能的基础上增加安全框架：
- **USM（User-based Security Model，基于用户的安全模型）**：负责身份认证与数据加密。认证算法：**HMAC-MD5-96、HMAC-SHA-96**；加密算法：**CBC-DES**（3DES、AES 为后续扩展）。
- **VACM（View-based Access Control Model，基于视图的访问控制模型）**：规定不同用户能访问 MIB 的哪些子树（视图），实现细粒度访问控制。
- **三种安全级别**：
  - noAuthNoPriv：无认证、无加密（最弱，等同裸报文）。
  - authNoPriv：只认证、不加密（防篡改、防伪造，但内容可见）。
  - authPriv：认证 + 加密（最强）。

### 11. SNMPv3 报文类型（8 种）
GetRequest、GetNextRequest、GetBulkRequest、SetRequest、Response、Trap、InformRequest、Report（管理站/代理报告无法处理的报文）。

### 12. 端口分配（高频考点）
- 管理站向代理发请求（Get/GetNext/Set）：目的端口 **UDP 161**（代理监听）。
- 代理向管理站发 Trap：目的端口 **UDP 162**（管理站监听）。
- 牢记：**161 是"被管端"（代理）的端口，162 是"管理端"收 trap 的端口**。

### 13. 易错提醒
- "轮询"是管理站主动 Get，占用管理流量；trap 是代理主动上报，能减少管理站轮询开销，但 trap 报文本身不可靠（UDP 无重传）。
- v3 的认证与加密是两个独立维度：认证解决"是谁、有没有被篡改"，加密解决"能不能被看到"。
- SNMP 与 CMIS/CMIP 的区别：CMIS/CMIP 是 OSI 体系、功能全但复杂笨重；SNMP 基于 TCP/IP、简单实用，是事实标准。
