# RXMCU_MotorMaster: take the RX26T's variables and waveforms beyond the debugger

[简体中文](README.md)

When debugging motor-control firmware in e² studio or CS+, current, speed and fault status often live in separate variables. Their addresses may change after a rebuild. Rather than repeatedly halting the CPU to inspect a watch window, why not let the MCU stream signals over UART while a PC reads parameters and displays logs?

This repository implements that **Windows desktop application**: MotorDebugStudio, built with WPF, ScottPlot and a custom RX26T UART5 binary protocol. It is not FOC firmware, a Modbus master, or a debug-probe memory reader. The PC sends protocol requests, and the target firmware determines which operations are accepted and which data are returned. There is no MCU firmware, board schematic or physical UART capture in this repository. Packet examples, bandwidth calculations and diagrams below are derived from the source, not claimed hardware measurements.

![Three-pane interface drawn from the XAML](docs/assets/gui-layout.svg)

## 1. From a workbench to the first variable

| Item | Actual configuration |
|---|---|
| PC | Windows with an SDK supporting .NET 8; target `net8.0-windows`, WinExe / WPF |
| Plotting | ScottPlot.WPF 5.1.57 |
| Serial | System.IO.Ports 10.0.3; 8 data bits, no parity, one stop bit |
| Initial selection | COM6 (first available port if absent after refresh), 115200 baud |
| Selectable baud | 115200, 230400, 375000, 460800, 921600, 1000000, 1500000 |
| Target | RX26T UART5, custom protocol v1.0; requires compatible target firmware and its matching CCRX MAP |
| Wiring preparation | Target TX → adapter RX, target RX ← adapter TX; respect the actual board ground reference, logic levels and isolation design. This repository does not establish a pin multiplex function, 3.3/5 V level or RS-485 wiring. |

See [MotorDebugStudio.csproj](MotorDebugStudio.csproj) and [ConnectionViewModel](ViewModels/ConnectionViewModel.cs). [UartTransport](Services/UartTransport.cs) opens the serial port with 80/160 ms read/write timeouts; request-response timeouts are separate.

From Windows PowerShell in the repository:

```powershell
dotnet restore .\MotorDebugStudio.csproj
dotnet build .\MotorDebugStudio.csproj
dotnet run --project .\MotorDebugStudio.csproj
```

First disconnect the power stage or keep it independently hardware-inhibited; limit initial checks to protocol and known side-effect-free read-only variables. A software STOP, serial disconnect or window close is not a hardware safety interlock.

1. Select the actual port and firmware baud under Connection and click **Connect**. Check System Log for `Port connected.` and possible `HELLO failed`.
2. File → **Import Variables From MAP...**, or browse and immediately import via MAP... in the right pane. Check parsed/in-range/imported/table counts and match the firmware build and variable addresses. After rebuilding firmware, **Refresh Addresses** updates existing addresses and inferable types by name.
3. Search on the left and use **Read Selected** first. Read All walks the table sequentially; for a large import, select only a few Auto rows and use **Read Auto**. Auto-refresh is off initially, defaults to 500 ms, accepts 50–5000 ms and uses a busy flag to avoid re-entry.
4. **Refresh Layout** fetches the channel names/units; **Run** starts scope streaming, not the motor. Stop ends scope streaming. Use a known static signal first rather than interpreting missing data, default zero or synthetic demonstration data as a measurement.
5. Write Selected sends the selected writable variable's write request. RUN/STOP/RESET/Switch under Commands use a separate command or write path, not part of the initial read-only checkout.

[MainWindow.xaml](MainWindow.xaml) defines a default window of 1680×980 (minimum 1280×760), left/center/right ratios 3:7:3, bottom log height 220 (minimum 120), and splitters. [App.xaml](App.xaml) loads the Light theme. On close, layout ratios and bottom height are saved in `%AppData%\MotorDebugStudio\layout.json`; failed loads fall back to defaults. See [MainWindow.xaml.cs](MainWindow.xaml.cs), [LayoutState](Models/LayoutState.cs) and [LayoutStateService](Services/LayoutStateService.cs).

## 2. How do two data paths share a serial connection?

![Request-response and unsolicited event paths](docs/assets/transport-flow.svg)

[MainViewModel](ViewModels/MainViewModel.cs) wires the components together, selecting UartTransport by default rather than TransportSimulator. Connection opens the port, performs HELLO, then starts its approximately 800 ms heartbeat only upon success. The top bar shows connection state and sample rate; HELLO capability and heartbeat details are hidden by _verboseLinkLogs=false (failed protocol requests can still log errors). However, `UartTransport.ConnectAsync` publishes Connected before HELLO, causing MainViewModel to kick off RefreshLayout and RefreshAll asynchronously. Do not assume the first wire frame must be HELLO; more than one request can be outstanding.

- Request path: `RequestAsync` assigns a 16-bit SEQ (starting at 1, skipping zero on wrap), establishes a pending task and writes under a send lock. HELLO, heartbeat and typed requests wait 700 ms; scope control waits 1000 ms.
- Receive path: SerialPort.DataReceived reads available bytes, passing fragments to [UartStreamDecoder](Services/UartFrameCodec.cs). Type 02 responses complete a task by sequence, while type 03 unsolicited events do not consume that task.
- [AppEventBus](Messaging/AppEventBus.cs) uses synchronous WPF Dispatcher.Invoke to marshal changes to the UI thread. This avoids background ObservableCollection updates but does not guarantee the UI or serial thread will remain unblocked at high event rates.
- Disconnect faults pending tasks, clears the pending dictionary and stops PC streaming. It does not explicitly issue an MCU SCOPE_CTRL(stop) or MOTOR_CTRL(stop).

Commands from [UartProtocolModels.cs](Models/UartProtocolModels.cs) and the [original protocol notes](docs/PROTOCOL_UART_BIN_V1.md):

| CMD | Name | Request / response data or event |
|---|---|---|
| 0001 | HELLO | empty / proto_ver:u16 + caps:u32 |
| 0002 | HEARTBEAT | empty / loop_tick:u32 + mode:u8 + rxDrop:u16 + txDrop:u16 |
| 0100 | MOTOR_CTRL | mode:u8 (UI RUN=1, STOP=0, RESET=3) |
| 0300 | READ_TYPED | addr:u32 + type:u8 + count:u16 / type:u8 + count:u16 + raw |
| 0301 | WRITE_TYPED | addr:u32 + type:u8 + count:u16 + raw |
| 0400 | SCOPE_LAYOUT | empty / count:u8, then each channel's id, type, nameLen, UTF-8 name, unitLen, UTF-8 unit |
| 0401 | SCOPE_CTRL | enable:u8 + periodMs:u16 / enabled:u8 + appliedPeriod:u16 + count:u8 |
| 8001 | EVT_LOG_TEXT | UTF-8 MCU log event |
| 8400 | EVT_SCOPE_DATA | sampleSeq:u32 + chCount:u8 + F32 values[chCount] |

Every response payload starts with status:u8, err:u8 and detail:u16 (four bytes), followed by the data in the table; status zero means success. Defined errors include CRC 01, length 02, command 03, parameter 05, forbidden address 07 and internal 08. ReadBlock 0302, WriteBlock 0303 and Raw appear in enums but are not wired into the current transport/UI operations. HELLO capability bits 0–8 are Hello, Heartbeat, MotorControl, ReadTyped, WriteTyped, ReadBlock, WriteBlock, EventLog and Scope, but the current UI does not gate features by this mask.

### Calculate a real frame on paper

![Actual HELLO bytes and CRC range](docs/assets/uart-frame.svg)

The project calls the protocol UART5 v1.0, but the actual [UartFrameCodec.ProtocolVersion](Services/UartFrameCodec.cs) header VER is **0x02**. The proto_ver in a HELLO response is a separate u16 field, not necessarily equal to the header byte. The current receive decoder does not explicitly validate VER. The 16-bit fields and CRC are little-endian, and Windows BitConverter interprets floats as IEEE754 single precision little-endian.

`55 AA | VER TYPE SEQ(u16) CMD(u16) LEN(u16) | PAYLOAD | CRC(u16)`

[Crc16Ccitt](Services/Crc16Ccitt.cs) covers VER through payload (excludes SOF and CRC), with poly=0x1021, init=0xFFFF, no reflection and no final XOR. The standard check string `123456789` gives 0x29B1. LEN excludes the 10-byte header and 2-byte CRC. Here are offline-generated examples: HELLO seq=1, reading the default speed reference address with seq=2, and a hypothetical response reporting 500.0. They are not wire captures.

```text
HELLO:
55 AA 02 01 01 00 01 00 00 00 ED 35
READ_TYPED request (0x1DC0, F32=07, count=1):
55 AA 02 01 02 00 00 03 07 00 C0 1D 00 00 07 01 00 AA 66
READ_TYPED response (synthetic value 500.0):
55 AA 02 02 02 00 00 03 0B 00 00 00 00 00 07 01 00 00 00 FA 43 EC 5F
```

Reading backwards from the response: `EC 5F` is CRC 0x5FEC; `00 00 FA 43` is float 500.0; `07 01 00` denotes one F32 value. The first four zero bytes are status/err/detail. The request is 19 bytes, the response 23. Reproduce the bytes with Python's standard library (no serial port access):

```python
import struct, binascii

def frame(kind, seq, cmd, payload=b""):
    body = struct.pack("<BBHHH", 2, kind, seq, cmd, len(payload)) + payload
    return b"\x55\xaa" + body + struct.pack("<H", binascii.crc_hqx(body, 0xffff))

print(frame(1, 1, 1).hex(" "))
print(frame(1, 2, 0x0300, struct.pack("<IBH", 0x1dc0, 7, 1)).hex(" "))
print(frame(2, 2, 0x0300, b"\0"*4 + struct.pack("<BHf", 7, 1, 500.0)).hex(" "))
```

The receiver limits payload to 240 bytes (252 total). With a buffer of at least 12 bytes and no SOF found it clears the buffer; if the final byte is 55 and AA arrives in the next Feed, sync may be lost. On a CRC failure it removes the first byte and immediately returns false; on excessive LEN it drops the two SOF bytes and returns false. A valid following frame may therefore wait for a further Feed before handling. This is not a full fault-tolerant link decoder. Responses match SEQ, not CMD as well. If diagnosing timeouts or misrouted frames, compare actual captures against LEN/CRC, SEQ/CMD, version and target decode behavior. These are source-level observations, not measured failure probabilities.

## 3. The dangerous part of changing firmware is reading the wrong variable successfully

A CCRX MAP is the linker's symbol-to-address listing. It changes across builds. The original README identifies these eight bindings as coming from an RX26T MAP; no matching target MAP is included here. They are only the PC's initial bindings, not validated addresses for another firmware. See [BuildDefaultParameters](ViewModels/ParamViewModel.cs).

| Symbol | Address | Type | Initial target | Range | W / safety / Auto |
|---|---|---|---:|---|---|
| com_u1_system_mode | 0x00001801 | U8 | 0 | 0–3 | Y / 2 / Y |
| com_f4_ref_speed_rpm | 0x00001DC0 | F32 | 500 rpm | 0–6000 | Y / 2 / Y |
| com_f4_speed_rate_limit_rpm | 0x00001DC4 | F32 | 1000 rpm/s | 0–20000 | Y / 1 / N |
| com_f4_overspeed_limit_rpm | 0x00001DC8 | F32 | 4500 rpm | 100–12000 | Y / 2 / N |
| com_u1_ctrl_loop_mode | 0x00001807 | U8 | 0 | 0–4 | Y / 1 / N |
| com_u1_sw_userif | 0x00001805 | U8 | 0 | 0–2 | Y / 1 / N |
| g_u1_system_mode | 0x00001802 | U8 | 0 | 0–255 | N / 0 / Y |
| com_u1_enable_write | 0x00001803 | U8 | 0 | 0–1 | N / 0 / N |

W is a UI flag, safety≥2 requires another confirmation, and Auto selects a row for auto-reading without enabling the timer. Actual target-side permissions and physical limits must be established separately. Type IDs U8=1, S8=2, U16=3, S16=4, U32=5, S32=6, F32=7 have lengths of 1/1/2/2/4/4/4 bytes. The GUI transfers one value at a time.

[CcrxMapParser](Services/CcrxMapParser.cs) is a text parser, not ELF/DWARF:

```text
_com_f4_ref_speed_rpm
    00001DC0    4 data
_g_u1_system_mode
    00001802    1 data
```

This synthetic snippet shows its pattern: an isolated underscore-prefixed name, then up to three following lines searched for a six- to eight-digit hexadecimal address. It accepts decimal size + data or an address-only match (size=0). It strips the initial underscore, deduplicates by name while preferring explicit sizes and sorts by address. Import initially filters addresses to 0x00000000–0x0013FFFF (a PC-side filter, not a validated target memory allowlist). Names such as `_f4_` and `_u1_` take precedence over sizes (1/2/4 → unsigned, otherwise U32). Total array length, structure size and naming conventions are not definitive type evidence. Units are heuristics: speed→rpm, temp→C, volt/vdc→V, current/iq/id→A, not actual target metadata.

The menu actions have different meanings:

- **Import** rebuilds the table: com_ prefix implies writable; system_mode and speed are safety=2, other writable rows safety=1. Type ranges are generic (F32 ±1e9), not business limits. For matching names it preserves Auto/Note/Current/Target only; even a previous 0–6000 rpm range may be replaced. Review each address, type, W and actual application limit.
- **Refresh Addresses** updates matching rows' address and inferable type when size is explicit. An unmatched row becomes Stale/NOT FOUND but retains its old address and write capability. It does not reapply the initial import's address range check; do not operate on unmatched addresses.
- **Add Custom Variable** takes name/address/type/unit/writable/note, with W initially unchecked. Parsing tries hexadecimal before decimal: `1801` is hex, so use the explicit 0x prefix. The add operation checks the same range and replaces duplicate names. The table Address/W fields can also be edited; these are not trust boundaries.

[WriteSelectedAsync](ViewModels/ParamViewModel.cs) does Writable → Min/Max → second confirmation when required → PendingWrite → WRITE_TYPED ACK → READ_TYPED → CurrentValue update or Stale. A subtle but important detail: **the ordinary write route checks that a readback exists, not that it equals the requested value**. It nevertheless logs “ACK + Readback verified”. Independently verify numerical equality/tolerance and actual target state; integer encoding clamps then converts, F32 rounds, and the response type is used without strictly comparing it to the requested type. The default com_u1_enable_write is read-only in the GUI, but its value is not used as a write gate. Switch toggles the ctrl loop mode TargetValue between 0 and 1 rather than first reading actual mode. UI flags, ACK and an existing readback do not establish motor safety.

## 4. A plot repainting at 25 Hz is not a 25 Hz sample rate

[ScopeViewModel](ViewModels/ScopeViewModel.cs) creates eight channels and 2400-point lists per channel, with a 20 ms default requested period (code clamps to 1–1000 ms; current XAML has no period editor). SCOPE_LAYOUT updates names and units for only the first eight entries, ignoring the returned IDs/types for mapping. Run requests target start; only an enabled response starts the PC stream and updates the applied period. Each EVT_SCOPE_DATA carries one sample group, not a multi-frame batch. Its payload must be exactly `5+4*N` bytes, with every value interpreted as F32 even when metadata says U16. After the PC stops streaming it discards scope events. Stop does not separately verify the MCU's stop-result status; Pause/Replay and AutoScale commands exist but have no current UI binding.

Here is a generated sample event with sampleSeq=100, values 1.0/-2.5/3.0/24.0. These values are hypothetical, not specific physical signals:

```text
55 AA 02 03 00 00 00 84 15 00 64 00 00 00 04
00 00 80 3F 00 00 20 C0 00 00 40 40 00 00 C0 41 30 2B
```

There are 33 bytes and CRC=0x2B30. With eight channels, length = 12 + 5 + 32 = 49 bytes. 8N1 takes ten bits per byte. At 115200 baud, the ideal dedicated receive-direction budgets are:

| N | bytes/event | Wire time per frame | Ideal max groups/s | 20 ms / 50 groups per sec occupancy |
|---:|---:|---:|---:|---:|
| 1 | 21 | 1.823 ms | 548.6 Hz | 9.1% |
| 4 | 33 | 2.865 ms | 349.1 Hz | 14.3% |
| 8 | 49 | 4.253 ms | 235.1 Hz | 21.3% |

These are ideal MCU→PC bounds before logs, responses, USB bridge overhead, firmware scheduling or driver delays. A hypothetical 1 ms/8-channel stream requires 490 kbit/s, beyond 115200 baud. At 20 ms and no loss, 2400 points/channel hold about 48 seconds. Gaps can change the time represented by the plot because its X axis is Samples, not device timestamps.

[MainWindow.RenderPlot](MainWindow.xaml.cs) uses a 40 ms DispatcherTimer (at most around 25 refreshes/s). If DataVersion changed, it copies visible buffers, clears the plot, adds Signal series and refreshes. It does not repaint directly for every sample. The transport's reported sampleRate is the count of received events since streaming started divided by elapsed seconds, not a rate computed from sampleSeq gaps. SampleBatch receives zero Drop/Buffer/Latency fields, so these zero display values do not prove zero loss or delay. ParamViewModel uses channel positions 0/2/3 for internal speed/iq/vdc and `old*0.98+35*0.02` for a temperature placeholder (not a measurement); the runtime cards are not present in current XAML. Confirm timing against a known reference rather than trusting a smooth curve.

## 5. What can the simulator establish without an MCU?

[TransportSimulator](Services/TransportSimulator.cs) implements ITransportService separately: virtual COM ports, 200 ms connect, simulated HELLO proto=0x0100 and Hello/Heartbeat/Scope/EventLog caps. Its eight-channel layout is speed_rad, iq_ref_ctrl, iq_ad, vdc, iu, iv, iw and err_status (last marked U16). Every 50 ms it generates 16 samples per channel, nominally 320 samples/s, using sinusoidal phases with varying increments by channel and up to ±0.025 random noise. Every 200 ticks (nominally 10 s) it publishes F_SIM warning. It calls the event bus directly, bypassing UART frames, CRC, the physical port and target firmware. Reads return random numbers from 0–10 and writes merely log and return true; there is no register storage for readback or actual control validation. Current MainViewModel sets `UseUartTransportByDefault = true`, with no simulator switch in the visible UI. Changing this constant in a separate checkout and rebuilding is necessary to use the simulator (not done in this documentation update).

The [AutoTestViewModel](ViewModels/AutoTestViewModel.cs) retained from the development log implements HELLO → HEARTBEAT → LAYOUT → 20 ms scope for 1.2 s, at least eight events → read mode/reference → write back the previous reference and check delta≤0.01 → MOTOR_CTRL STOP. MainViewModel no longer instantiates it and current XAML has no auto-test entry. It performs actual writes/commands and does not unconditionally STOP hardware on exceptions, so this is not a tested button or a first-connect read-only workflow. [SessionViewModel](ViewModels/SessionViewModel.cs) and [SessionService](Services/SessionService.cs) retain JSON profiles and log/fault CSV exports (not waveform samples). Theme toggle, auto-test and session import/export entries were removed from the current UI; older requirements may differ. Layout persistence remains.

## 6. Start troubleshooting at the relevant layer

| Symptom | Check first |
|---|---|
| Connect but HELLO failed | Actual serial connection, baud/8N1, target VER 02, SOF/CRC/LEN. Connected is published before HELLO; the failure catch does not Disconnect. |
| Read Selected becomes Stale | Target address permission, type/count/response length, MAP/firmware build consistency. “Read all complete” means the loop finished, not every row succeeded. |
| ACK but unexpected value | Type/float rounding, changed limits after import, numerical readback and whether firmware overwrites the variable. Do not just trust the verified label. |
| Scope has no data | Channel order, enabled/period/count in start response, TYPE=03/CMD=8400, exact payload length and CRC. |
| Slow UI | Reduce polling rows and compare sampling period, calculated line occupancy, redraws and synchronous dispatcher blocking. Log/fault collections have no explicit cap; test long sessions. |
| MCU fault only in System Log | EVT_LOG_TEXT enters the MCU log, not an automatically parsed FaultEvent. Fault Timeline receives structured CMD_FAIL, simulated F_SIM and similar fault events; it is not independent evidence of MCU protection. |

## 7. Evidence and release gates

The original [Development Log](docs/DEVELOPMENT_LOG.md) records a February 13, 2026 build with zero errors and notes a SkiaSharp.Views.WPF NU1701 compatibility warning. That is a historical report, not a new WPF/hardware test. This documentation update was performed in a Linux environment without dotnet SDK/Windows WPF; no new build, GUI run, COM or MAP import was performed. Source review, independent offline CRC byte calculations, rendered SVGs and relative links were checked. The [AGENTS](AGENTS.md) quality gates to repeat in Windows include:

- Successful build; COM connect/disconnect, HELLO and heartbeat; disconnect/timeout/malformed-frame tests.
- MAP import and refresh for the matching firmware, including NOT FOUND, unusual sizes/types; use known read-only variables first.
- With the power stage independently inhibited, use only explicitly permitted harmless test variables for write, numerical readback, denial and range checks. Ensure real actuators cannot be affected.
- Scope start/stop, event counts/CRC/repaint, fault/log behavior, long-running GUI performance, persistent layout. Actual rates, loss and control performance require target-side test evidence.

| File | Purpose |
|---|---|
| [PRD](docs/PRD.md) | Original functional and non-functional requirements, including historical design |
| [Architecture](docs/ARCHITECTURE.md) | Original layering and protocol boundaries |
| [Protocol](docs/PROTOCOL_UART_BIN_V1.md) | Original UART5 protocol document |
| [Development Log](docs/DEVELOPMENT_LOG.md) | Evolution and build record from 2026-02-13 |
| [Codex configuration](docs/CODEX_CONFIGURATION_ADVANCED.md) | Auxiliary project development configuration |
| [GUI professional stack](docs/GUI_PROFESSIONAL_STACK.md) | WPF diagnostics, MCP/skill choices and original references |

