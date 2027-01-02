# RXMCU_MotorMaster：让 RX26T 的变量和波形走出调试器

[English version](README.en.md)

在 e² studio 或 CS+ 里看电机控制程序，常常会遇到一个实际问题：电流、速度、错误状态散落在不同变量里，每次换工程地址还可能改变。相比不断暂停 CPU 查看 Watch，能否让 MCU 通过 UART 主动送出一组波形，在 PC 上同时读参数、看日志？

这个仓库实现的是这样的 **Windows 上位机**：应用名 MotorDebugStudio，使用 WPF、ScottPlot 和一套 RX26T UART5 自定义二进制协议。它不是电机 FOC 固件，不是 Modbus 主站，也不依赖调试器直接读内存。PC 仅向目标发送协议规定的请求，由目标固件决定是否接受、返回什么数据。仓库没有 MCU 固件、板级原理图或实际串口抓包；本文的字节示例、速率与界面示意均由当前源码计算或重画，而非宣称实测。

![源代码所对应的三栏调试界面示意](docs/assets/gui-layout-zh.svg)

## 1. 从工作台到第一条变量

| 项目 | 实际配置 |
|---|---|
| PC | Windows，支持 .NET 8 的 SDK（目标 `net8.0-windows`，WinExe / WPF） |
| 绘图 | ScottPlot.WPF 5.1.57 |
| 串口 | System.IO.Ports 10.0.3；8 data bits、无校验、1 stop bit |
| 初始选择 | COM6（若不存在则刷新为首个可用端口）、115200 baud |
| 可选波特率 | 115200、230400、375000、460800、921600、1000000、1500000 |
| MCU 侧 | RX26T UART5，自定义协议 v1.0；需要另外匹配的目标固件与同次构建的 CCRX MAP |
| 连线准备 | 目标 TX → 转接器 RX，目标 RX ← 转接器 TX，并按实际板卡地参考、逻辑电平与隔离设计连接。此仓库无引脚表或电平资料，不假定 UART5 的具体复用脚、3.3/5 V 或 RS-485。 |

从 [MotorDebugStudio.csproj](MotorDebugStudio.csproj) 和 [ConnectionViewModel](ViewModels/ConnectionViewModel.cs) 可以找到这些配置。上位机通过 [UartTransport](Services/UartTransport.cs) 打开串口，读/写超时分别为 80/160 ms，协议请求的应答超时独立计算。

Windows PowerShell，在仓库目录中执行：

```powershell
dotnet restore .\MotorDebugStudio.csproj
dotnet build .\MotorDebugStudio.csproj
dotnet run --project .\MotorDebugStudio.csproj
```

先断开功率级或保持硬件处于独立安全禁止状态；首次测试只检查协议与已知无副作用的只读变量。不要把软件 STOP、串口断开或窗口关闭当成硬件安全联锁。

1. 右侧 Connection 选择实际 COM 口与目标固件波特率，点 **Connect**。观察 System Log 中 `Port connected.` 与可能的 `HELLO failed`。
2. File → **Import Variables From MAP...**，或右侧 MAP... 浏览并立即导入。确认下方的 parsed/in-range/imported/table 数量，核对当前固件版本和变量地址。更换固件后，**Refresh Addresses** 按名称更新已有变量的地址及可推断的类型。
3. 在左栏搜索变量，先 **Read Selected**。Read All 会串行读取整个表；导入大量符号时，可先只勾选少数 Auto，再用 **Read Auto**。自动刷新默认关闭、间隔默认 500 ms，允许 50–5000 ms，有防重入标志。
4. 右侧 **Refresh Layout** 获取通道名称/单位，点 **Run** 开启 scope（不是电机 RUN），观察曲线和日志。Stop 关闭 scope。首测用已知静态信号，避免把无数据、默认零或随机演示数据当作真实值。
5. 左侧 Write Selected 才发送所选可写变量的写请求。右侧 Commands 的 RUN/STOP/RESET/Switch 属于另一条命令/变量写入路径，不纳入首次只读联调。

源文件 [MainWindow.xaml](MainWindow.xaml) 定义窗口默认 1680×980、最小 1280×760，左变量/中波形/右控制默认 3:7:3，底部日志 220（最小 120），均有分割条。应用启动使用 Light 主题（[App.xaml](App.xaml)）；关闭保存比例和底部高度到 `%AppData%\MotorDebugStudio\layout.json`，读取失败回默认值。参见 [MainWindow.xaml.cs](MainWindow.xaml.cs)、[LayoutState](Models/LayoutState.cs)、[LayoutStateService](Services/LayoutStateService.cs)。

## 2. 两个字节流共用一条串口，怎么不串台？

![请求应答与异步事件的实际数据通路](docs/assets/transport-flow-zh.svg)

调用顺序由 [MainViewModel](ViewModels/MainViewModel.cs) 组装：默认实例化 UartTransport，而不是 TransportSimulator；Connection 打开串口后 HELLO，成功才启动约 800 ms 心跳。当前顶栏仅显示连接状态与采样率，HELLO 能力/心跳明细因 _verboseLinkLogs=false 隐藏（失败的协议日志仍可见）。注意 `UartTransport.ConnectAsync` 在 HELLO 前已发布 Connected，MainViewModel 收到 Connected 即异步触发 RefreshLayout 和 RefreshAll；因此不能假设第一个出线帧一定是 HELLO。从协议分析角度，必须能处理多个未完成请求。

- 请求路径：`RequestAsync` 领取 16 位 SEQ（从 1 开始，回绕跳过 0），建立待应答任务，然后在发送锁内写串口；对 HELLO、心跳、typed 等等待 700 ms，scope control 1000 ms。
- 接收路径：SerialPort.DataReceived 读可用字节，交给 [UartStreamDecoder](Services/UartFrameCodec.cs)，允许申请读取与接收分片大小不同。应答 TYPE=02 按 SEQ 找任务；事件 TYPE=03 不消耗该任务。
- [AppEventBus](Messaging/AppEventBus.cs) 用 WPF Dispatcher.Invoke 把事件同步切至 UI 线程，避免后台线程更新 ObservableCollection；这不代表高频事件不会阻塞 UI 或串口线程。
- 断开时取消所有未完成任务并清除字典，停止 PC streaming。没有显式 MCU SCOPE_CTRL(stop) 或 MOTOR_CTRL(stop) 在 Disconnect 内自动发送。

协议命令来自 [UartProtocolModels.cs](Models/UartProtocolModels.cs) / [原始协议说明](docs/PROTOCOL_UART_BIN_V1.md)：

| CMD | 名称 | 请求 / 应答数据或事件 |
|---|---|---|
| 0001 | HELLO | 空 / proto_ver:u16 + caps:u32 |
| 0002 | HEARTBEAT | 空 / loop_tick:u32 + mode:u8 + rxDrop:u16 + txDrop:u16 |
| 0100 | MOTOR_CTRL | mode:u8（界面 RUN=1、STOP=0、RESET=3） |
| 0300 | READ_TYPED | addr:u32 + type:u8 + count:u16 / type:u8 + count:u16 + raw |
| 0301 | WRITE_TYPED | addr:u32 + type:u8 + count:u16 + raw |
| 0400 | SCOPE_LAYOUT | 空 / count:u8 + 每通道 id、type、nameLen、UTF-8 name、unitLen、UTF-8 unit |
| 0401 | SCOPE_CTRL | enable:u8 + periodMs:u16 / enabled:u8 + appliedPeriod:u16 + count:u8 |
| 8001 | EVT_LOG_TEXT | UTF-8 MCU 日志事件 |
| 8400 | EVT_SCOPE_DATA | sampleSeq:u32 + chCount:u8 + F32 values[chCount] |

所有应答的 payload 先含 status:u8、err:u8、detail:u16（4 字节），随后才是表里的 data；status 为零表示 ACK 成功。错误码定义有 CRC 01、长度 02、命令 03、参数 05、禁止地址 07、内部 08。ReadBlock 0302、WriteBlock 0303 和 Raw 类型在 enum 中有定义，但当前 UI/transport 未提供相应操作，不应视为已实现功能。HELLO 能力掩码定义 0–8 位（Hello、Heartbeat、MotorControl、ReadTyped、WriteTyped、ReadBlock、WriteBlock、EventLog、Scope），实际界面未按掩码禁用功能。

### 拿一帧真正算一遍

![HELLO的实际字节与CRC范围示意](docs/assets/uart-frame-zh.svg)

名字叫 UART5 protocol v1.0，但 [UartFrameCodec.ProtocolVersion](Services/UartFrameCodec.cs) 的 header VER 实际为 **0x02**。HELLO response 中的 proto_ver 是另一独立 u16 值，不应直接等同于 header VER。接收代码当前也未显式校验 VER。16 位字段与 CRC 采用 little-endian，浮点型在 Windows 主机以 BitConverter 解释为 IEEE754 单精度 little-endian。

`55 AA | VER TYPE SEQ(u16) CMD(u16) LEN(u16) | PAYLOAD | CRC(u16)`

CRC 计算仅取 VER 到 payload（不含 SOF 和 CRC 本身），[Crc16Ccitt](Services/Crc16Ccitt.cs) 使用 poly=0x1021、init=0xFFFF、无反射、无最终异或，标准自检 `123456789` 得 0x29B1。LEN 不含 10 字节头和 2 字节 CRC。下面是离线构造的 HELLO seq=1、读取默认 speed 地址 seq=2、以及假定目标返回 500.0 的示例，应答不是抓包：

```text
HELLO:
55 AA 02 01 01 00 01 00 00 00 ED 35
READ_TYPED request (0x1DC0, F32=07, count=1):
55 AA 02 01 02 00 00 03 07 00 C0 1D 00 00 07 01 00 AA 66
READ_TYPED response (synthetic value 500.0):
55 AA 02 02 02 00 00 03 0B 00 00 00 00 00 07 01 00 00 00 FA 43 EC 5F
```

从应答末尾往前看：`EC 5F` 对应 CRC 0x5FEC；`00 00 FA 43` 是 float 500.0；其前 `07 01 00` 表示一个 F32。前四个 00 是 status/err/detail。请求 19 字节，应答 23 字节。可用 Python 标准库在任何 PC 离线复算（不会打开串口）：

```python
import struct, binascii

def frame(kind, seq, cmd, payload=b""):
    body = struct.pack("<BBHHH", 2, kind, seq, cmd, len(payload)) + payload
    return b"\x55\xaa" + body + struct.pack("<H", binascii.crc_hqx(body, 0xffff))

print(frame(1, 1, 1).hex(" "))
print(frame(1, 2, 0x0300, struct.pack("<IBH", 0x1dc0, 7, 1)).hex(" "))
print(frame(2, 2, 0x0300, b"\0"*4 + struct.pack("<BHf", 7, 1, 500.0)).hex(" "))
```

接收器默认限制 payload≤240、总长≤252。若找不到 SOF，当前在 buffer≥12 时清空；如果最后一字节刚好是 55、下一次 Feed 才是 AA，可能丢同步。错误 CRC 时移除首字节立即返回 false；错误长度时移除 SOF 两字节立即返回 false，后续完整帧要等下一次 Feed 才可能被处理。它并非完整的恶劣链路纠错器。应答当前以 SEQ 匹配、未额外比对 CMD；若怀疑超时或串帧，应对照实际抓包，同时核实 LEN/CRC、SEQ/CMD、版本和目标端解析。这些都是源码边界，尚未实测触发概率。

## 3. 换了固件，最危险的不是读不到，是读到另一个变量

CCRX MAP 是链接器的符号到地址清单，不是每次都可复用的固定配置。默认内置的八项来自原始 README 指明的 RX26T MAP，未随项目附带当前固件 MAP，故下表仅表示 PC 初始绑定位；不保证任一新固件中地址有效。详见 [BuildDefaultParameters](ViewModels/ParamViewModel.cs)。

| 符号 | 地址 | 类型 | 初始写值 | 范围 | W / safety / Auto |
|---|---|---|---:|---|---|
| com_u1_system_mode | 0x00001801 | U8 | 0 | 0–3 | Y / 2 / Y |
| com_f4_ref_speed_rpm | 0x00001DC0 | F32 | 500 rpm | 0–6000 | Y / 2 / Y |
| com_f4_speed_rate_limit_rpm | 0x00001DC4 | F32 | 1000 rpm/s | 0–20000 | Y / 1 / N |
| com_f4_overspeed_limit_rpm | 0x00001DC8 | F32 | 4500 rpm | 100–12000 | Y / 2 / N |
| com_u1_ctrl_loop_mode | 0x00001807 | U8 | 0 | 0–4 | Y / 1 / N |
| com_u1_sw_userif | 0x00001805 | U8 | 0 | 0–2 | Y / 1 / N |
| g_u1_system_mode | 0x00001802 | U8 | 0 | 0–255 | N / 0 / Y |
| com_u1_enable_write | 0x00001803 | U8 | 0 | 0–1 | N / 0 / N |

W 是 UI flag，safety≥2 二次确认，Auto 表示选中自动读而非自动刷新已打开。实际 MCU 权限与物理安全值要独立确认。类型号 U8=1、S8=2、U16=3、S16=4、U32=5、S32=6、F32=7，长度分别 1/1/2/2/4/4/4，每次传一个值。

[CcrxMapParser](Services/CcrxMapParser.cs) 做的是一个轻量文本解析器，不是 ELF/DWARF：

```text
_com_f4_ref_speed_rpm
    00001DC0    4 data
_g_u1_system_mode
    00001802    1 data
```

这个自拟 MAP 片段能展示匹配条件：独立行 `_名称`，随后 1–3 行查找 6–8 位十六进制地址，优先采用带十进制 size + data 的匹配，也接受仅地址（size=0）。去掉前导下划线，按名称去重、优先保留显式大小，按地址排序。首次 import 仅取地址 0x00000000–0x0013FFFF（这是 PC 过滤范围，不是目标认证的 RAM 白名单）；`_f4_`、`_u1_` 等名称模式优先推断类型，size 1/2/4 兜底为 unsigned，其他默认 U32。不能仅凭数组总长度、结构体或猜测命名确定真实类型。名称含 speed 估计单位 rpm，temp→C，volt/vdc→V，current/iq/id→A，亦非目标元数据。

两个菜单区别要记牢：

- **Import**：重新生成参数表；以 `com_` 开头判定可写，system_mode/speed safety=2，否则可写=1；范围按类型推断，F32 是 ±1e9，非业务范围。旧名称匹配时仅保留 Auto、Note、Current/Target；原来 0–6000 的 speed 业务范围也可能被替换。注意导入后逐行核对 W、地址、尺寸与实际限值。
- **Refresh Addresses**：现有行按名更新地址及有显式 size 的类型，未匹配只标 Stale 和 NOT FOUND，并未清除旧地址/禁止写，也不重复初次导入地址过滤。不要对 NOT FOUND 的旧地址做读写。
- **Add Custom Variable**：右侧填 name/address/type/unit/writable/note；默认不勾 W。地址解析先十六进制再尝试十进制，输入 `1801` 会按 hex，明确使用 0x 前缀。新增按上述范围检查，重名会替换。左表 Address/W 本身也可编辑，不能当成可信安全边界。

写过程见 [WriteSelectedAsync](ViewModels/ParamViewModel.cs)：Writable → Min/Max 检查 → 必要时二次确认 → PendingWrite → WRITE_TYPED ACK → READ_TYPED → 更新 CurrentValue 或 Stale。重要细节：当前普通写路径 **只检查 readback 存在，并未比较目标数值与返回值是否相等**，但会打印 “ACK + Readback verified”。因此仍需独立核对实际数值/误差及目标状态；整数编码会 clamp 再转换，F32 也会舍入，响应实际类型被使用但未与请求类型严格比对。默认 `com_u1_enable_write` 只被读取，PC 并未以其数值作为写门控。右侧 Switch 切换 ctrl loop mode 的 TargetValue 0/1，而非先读取真实 mode。UI checked、ACK、readback 有效都不等于电机安全。

## 4. 波形刷新 25 Hz，不代表采样率只有 25 Hz

[ScopeViewModel](ViewModels/ScopeViewModel.cs) 预建八个通道与 2400 点/通道缓冲列表，周期默认 20 ms（代码限 1–1000 ms，当前 XAML 无周期输入框）。SCOPE_LAYOUT 只更新前八个标签的名称、单位，忽略返回 id/type 的映射，按列表顺序显示。Scope Run 先请求目标控制，目标应答启用并返回实际 period 后才开启 PC stream。每个 EVT_SCOPE_DATA 是一个采样组，而非一批多帧，payload 必须恰好 `5+4*N` 字节，所有数值按 F32 解释（即便元数据标 U16）。停止后 UI 丢弃 scope event；没有保证 STOP 应答状态的独立确认，切换 Pause/Replay 和 AutoScale 虽有 ViewModel 命令但当前 UI 无绑定入口。

举例：构造 seq=100、四通道 1.0/-2.5/3.0/24.0 的事件（假定数据，不代表实际通道物理量）：

```text
55 AA 02 03 00 00 00 84 15 00 64 00 00 00 04
00 00 80 3F 00 00 20 C0 00 00 40 40 00 00 C0 41 30 2B
```

这是 33 字节，CRC=0x2B30。换成八通道，长度 = 12 + 5 + 32 = 49 字节。8N1 的每字节在线占 10 bit，所以在 115200 baud 的理想独占数据线：

| N | bytes/event | 一帧线时 | 理论最大组率 | 20ms/50组每秒的占用 |
|---:|---:|---:|---:|---:|
| 1 | 21 | 1.823 ms | 548.6 Hz | 9.1% |
| 4 | 33 | 2.865 ms | 349.1 Hz | 14.3% |
| 8 | 49 | 4.253 ms | 235.1 Hz | 21.3% |

这里是 MCU→PC 方向的理想上限，未包含日志/应答、USB 转换、固件任务调度或驱动时延。若设想 1ms/8ch/115200，需 490 kbit/s，显然超出。反之 20ms 的 50 Hz 数据如果无丢失，2400 点/CH 存约 48 秒。真实丢帧可能缩短/延长时间含义，因为绘图 X 轴只是 Samples，不是设备时间戳。

[MainWindow.RenderPlot](MainWindow.xaml.cs) 用 40ms DispatcherTimer（上限约25次刷新/s），仅 DataVersion 有变化时清除旧 plot、复制可见缓冲为数组、重新 Add.Signal 和 Refresh；每样本到达不会直接画一次。当前 Transport 的 sampleRate 是启动 streaming 以来接收事件数 / 经过秒数，不用 sampleSeq 差分；SampleBatch 的 Drop/Buffer/Latency 传入 0，不能把 UI 零当成“实测零丢包/零延迟”。参数 VM 按通道下标 0/2/3 更新内部 speed/iq/vdc，温度则 `old*0.98+35*0.02` 是占位平滑，并非采集温度；这些 runtime cards 当前 XAML 未展示。波形需要与已知同步时间基准核对，而不是只看一条顺滑曲线。

## 5. 没有 MCU 时，模拟器能证明什么？

[TransportSimulator](Services/TransportSimulator.cs) 是单独 ITransportService 实现：虚拟 COM、200ms connect、模拟 HELLO proto=0x0100，cap 支持 Hello/Heartbeat/Scope/EventLog；动态布局八项 speed_rad、iq_ref_ctrl、iq_ad、vdc、iu、iv、iw、err_status（最后标 U16）。每 50ms timer 产生 16 点/通道，即 320 samples/s 的名义值，按通道改变正弦相位增速并叠加 ±0.025 内随机噪声；每 200 tick（名义约 10s）发布 F_SIM warning。它直接调用事件总线，绕过 UART 帧、CRC、真实串口和目标固件。读变量随机 0–10、写操作仅记录且返回 true，并未维护真实寄存器，故不能拿它验证写后同值或硬件闭环。当前 MainViewModel 中 `UseUartTransportByDefault = true`，没有主界面切 SIM 按钮；在独立副本改该常量重编译才能接入模拟器（此文未改动源码或运行）。

从旧开发日志保留的 [AutoTestViewModel](ViewModels/AutoTestViewModel.cs) 实现是 HELLO → HEARTBEAT → LAYOUT → scope 20ms 跑 1.2s、至少八次 event → read mode/reference → 把原参考值写回并比较差值≤0.01 → MOTOR_CTRL STOP；但当前主 VM 不实例化它，XAML 无 auto test 入口。不要把该流程当作已测试的按钮；它含实际写/命令，也未在异常后无条件发送硬件 STOP。[SessionViewModel](ViewModels/SessionViewModel.cs) / [SessionService](Services/SessionService.cs) 保留 JSON profile、logs/faults CSV（不包含波形样本 CSV）；当前界面 theme、auto-test、session import/export 入口均已移除，历史需求文档与最新界面不同。布局仍持久化。

## 6. 遇到问题，按哪一层排查？

| 现象 | 优先核对 |
|---|---|
| Connect 但 HELLO failed | 确认实际串口连接、目标 baud/8N1、目标 firmware VER 02、SOF/CRC/LEN；Connect 状态可能在 HELLO 前已发布，失败 catch 并未调用 Disconnect。 |
| Read Selected 变 Stale | 目标是否允许地址、type/count/返回长度，检查 MAP 是否与固件同一构建；日志 “Read all complete” 指轮询结束，不代表每行成功。 |
| ACK 但变量不等于预期 | 检查类型/float 精度、Min/Max 被 import 替换、readback 数值是否真实匹配、目标内部是否覆盖变量；不要只看 verified label。 |
| scope 无数据 | Refresh Layout 的通道顺序、启动应答 enabled/period/count、是否收到 TYPE=03 CMD=8400、实际 payload 长度与 CRC。 |
| UI 反应慢 | 缩小轮询变量数，比较采样周期、串口理论占用、UI plot 重绘和 Dispatcher 同步阻塞；日志/故障集合目前无上限裁剪，长时运行需要测试。 |
| MCU 故障只在 System Log | EVT_LOG_TEXT 进 MCU log，不自动解析 FaultEvent；Fault Timeline 收到 CMD_FAIL、模拟器 F_SIM 等结构化故障。它不是 MCU 硬件保护状态的独立证据。 |

## 7. 证据、验证与后续工程门槛

原 [Development Log](docs/DEVELOPMENT_LOG.md) 记录 2026-02-13 一次 `dotnet build` 0 errors、SkiaSharp.Views.WPF NU1701 compatibility warning；属于历史记录，并非该文档更新重做 WPF/硬件测试。此次在 Linux 环境无 dotnet SDK/Windows WPF，未执行实际 build/run/COM/MAP 导入。完成了源码路径审查、独立离线 CRC 字节复算、SVG 渲染和相对链接检查。建议在 Windows 独立复测以下门槛（[AGENTS](AGENTS.md) 的要求）：

- build 通过；COM 的 connect/disconnect + HELLO/heartbeat；断线/超时/错误帧防御性测试。
- 同固件 MAP 导入和地址刷新，含 NOT FOUND、非标尺寸与类型差异；先已知只读变量。
- 仅在功率级独立安全禁止且明确允许的测试变量上验证写、数值 readback、拒写与超范围，确认不会影响真实执行机构。
- scope 启停、数量/CRC/波形更新、故障与日志、长时 UI 性能、布局保存/恢复。真正采样率、丢帧、控制效果需要目标测试证据。

更多入口：

| 文件 | 用途 |
|---|---|
| [PRD](docs/PRD.md) | 原始功能与非功能要求（部分是历史设计） |
| [Architecture](docs/ARCHITECTURE.md) | 原始分层与协议边界 |
| [Protocol](docs/PROTOCOL_UART_BIN_V1.md) | 原始 UART5 协议文档 |
| [Development Log](docs/DEVELOPMENT_LOG.md) | 2026-02-13 演进与构建记录 |
| [Codex configuration](docs/CODEX_CONFIGURATION_ADVANCED.md) | 项目辅助开发配置说明 |
| [GUI professional stack](docs/GUI_PROFESSIONAL_STACK.md) | WPF 调试工具、MCP/Skills 选择说明与原始参考来源 |

