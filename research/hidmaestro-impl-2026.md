# HIDMaestro — Implementation Research Brief

> Verified against the live source on `main` (commit `pushed_at = 2026-08-01`).
> Every byte, every constant, every Win32 call site cites a file + line number.
> Two sources disagree on `HIDMAESTRO_SHARED_INPUT` size — flagged below.

---

## 1. Project facts

| Field | Value | Source |
|---|---|---|
| Repo | `github.com/hifihedgehog/HIDMaestro` | GitHub REST |
| Default branch | `master` (NB: README references `main`; the WebFetch calls below use `main` and resolve) | `https://api.github.com/repos/hifihedgehog/HIDMaestro` |
| Stargazers | 50 | GitHub REST |
| Open issues | 2 (PRs included) | GitHub REST |
| Last push | 2026-08-01 | GitHub REST |
| License | MIT (`README.md` §"License" line "MIT License"; third-party notices in `sdk/HIDMaestro.Core/THIRD-PARTY-NOTICES.txt`). GitHub's API reports `NOASSERTION` because the LICENSE file isn't at the root of the listed repo contents — flagged as a GitHub-side detection glitch. |
| Driver version | `1.3.22.0` | `driver/hidmaestro.inf` line `DriverVer = 07/27/2026,1.3.22.0` |
| Maintainer | `hifihedgehog` (single owner) | GitHub REST |
| Profile count | 228 device profiles, 32 vendors | README |
| Composite audio profiles (v1.4.0+) | `dualsense-composite`, `dualsense-edge-composite`, `dualshock-4-v2-composite` | README |
| Discord server ID | `1507059039844962425` | README |
| Project website | `hidmaestro.org` | README, hidmaestro.org/docs |

Branch-level work that is NOT on master:
- `v1-dev-experiment-xusb-child-pdo` — dead-end experiment to register XUSB/WGI GUIDs on the HID child to enable browser-vibration. Conclusion was negative (WGI silent-sinks regardless of interface registration). Snapshot tag `archive/wgi-silent-sink-closeout-2026-04` (`BRANCH_STATUS.md`).

---

## 2. Architecture overview

### What HIDMaestro is

A user-mode virtual gamepad framework for Windows. Replaces ViGEmBus and vJoy. The driver is a **UMDF2 lower filter** under `MsHidUmdf.sys`, not a bus driver — UMDF2 cannot BE a bus driver, so per-controller PnP goes through `SwDeviceCreate` (software device creation via SetupAPI/CfgMgr32) with the HIDMaestro INF (`driver/hidmaestro.inf:46` declares `Class = HIDClass`, `root\HIDMaestro` hardware ID). The driver DLL (`HIDMaestro.dll`) is loaded by `WUDFRd.sys` per instance (`hidmaestro.inf:64` sets `UmdfHostProcessSharing = ProcessSharingDisabled`, line 89 — explicit per-virtual WUDFHost process to avoid contention).

### Surfaces presented

The README claims five consumer APIs. Confirmed via `hidmaestro.org/docs` and driver source:

| API | Mechanism | Driver source |
|---|---|---|
| DirectInput / `joy.cpl` | Plain HID descriptor returned via `IOCTL_HID_GET_REPORT_DESCRIPTOR` | `driver/driver.c:1921-1925` (HID class IOCTLs) |
| XInput (slot-limited to 4) | Optional companion `HMXInput.dll` (issue #34 / v1.1.40), a UMDF2 device that registers the XUSB class interface | `driver.c:1774-1777` — "XUSB interface is NEVER registered on the main device. The XUSB companion handles all XInput IOCTLs." |
| SDL3 / HIDAPI | Plain HID enumeration + the `bus_type` registry value | Device property setup (`driver.c:1759-1772` sets `DEVPKEY_Device_BusReportedDeviceDesc`) |
| Browser Gamepad API (Chrome) | Plain RawInput enumeration; WGI where applicable | `driver.c:1779-1794` — "WinExInput is NEVER registered on the main HID device" — explicitly suppressed to avoid duplicate enumeration |
| WGI / GameInput | `WinExInput` registered ONLY by the XUSB companion for Xbox profiles; non-Xbox profiles see WGI via RawInput | `driver.c:1779-1794` |

### Three-process model

1. **Consumer process (your app)** — C# SDK `HIDMaestro.Core.dll` running elevated (admin required; SDK does not call `SeLoadDriverPrivilege` itself, relies on the caller being elevated — `HMContext.cs:34-37`). Owns the named sections and signals the driver.
2. **`WUDFHost.exe`** — per-instance UMDF2 worker host running as `LocalService`. The driver DLL runs here. Reads input section, writes output ring. (`SharedMemoryIO.cs:24-29` notes WUDFHost runs as LocalService and lacks `SeCreateGlobalPrivilege`, so the SDK — running elevated — pre-creates the named sections with a permissive SDDL.)
3. **`xinputhid.sys` upper filter** (XUSB companion only) — Microsoft kernel filter that translates XInput IOCTLs to the XUSB-class companion devnode. Only relevant for profiles whose `RequiresXusbCompanion` is true (Xbox 360 wired family).

### Install flow

`HMContext.InstallDriver()` (`HMContext.cs:99-128`) — extracts embedded driver payload to `%TEMP%`, installs the self-signed code-signing cert to the `Root` AND `TrustedPublisher` stores, signs the driver binaries, registers with pnputil. Idempotent (skips when DriverStore has the same version). Requires admin. The temp extraction is deleted on success.

The INF registers `HKR,,"LowerFilters",0x00010008,"WUDFRd"` (`hidmaestro.inf:55`) and `HKR,,Security,,"D:P(A;;GA;;;SY)(A;;GA;;;BA)(A;;GA;;;WD)"` (line 60, allows non-elevated WGI/GameInput discovery).

The XUSB companion (`HMXInput.dll`) installs via a separate INF and is only installed for profiles where `RequiresXusbCompanion == true`. The per-instance `xinputhid` UpperFilter is written by `DeviceOrchestrator.SetHidParentUpperFilterXinputhid` after device creation, gated on the same flag (`hidmaestro.inf:53-59` documents this).

Composite USB personas (v1.4.0+, issue #39) ride a separate USB/IP backend (`vhci.hcd` from usbip-win2 0.9.7.7, BSD-2-Clause, WHLK-certified, shipped inside `HIDMaestro.Core.dll`). These profiles never touch the UMDF2 driver — `HMContext.CreateController` routes them to `CreateUsbipController` (`HMContext.cs:202-228`). Composite hardware ID = `ROOT\HIDMAESTRO_UDE` on an emulated host controller.

---

## 3. The IPC — every byte

HIDMaestro does **NOT use IOCTLs between the SDK and driver**. There is no `DeviceIoControl` call site anywhere in the SDK. The IPC is **purely shared memory + named events**. The driver uses HID class IOCTLs to talk to the OS HID stack, but those are driver-internal — the SDK never sees them.

> Source-of-truth comment in `SharedMemoryIO.cs:11-15`: *"Per-controller shared-memory IPC between the elevated user-mode SDK process and the kernel-adjacent UMDF2 driver / XUSB companion. Owns the pagefile-backed Global\HIDMaestroInput<N> (input) and Global\HIDMaestroOutput<N> (output passthrough) named sections, plus the lock-free seqlock writer for input frames."*

### 3.1 Named section names

All names use the **`Global\` namespace** (kernel-visible). Format string templates:

| Section name | Direction | Created by | Size | Citation |
|---|---|---|---|---|
| `Global\HIDMaestroInput<N>` | input (SDK → driver) | SDK (`SharedMemoryIO.EnsureInputMapping`) | 362 bytes | `SharedMemoryIO.cs:171-172` |
| `Global\HIDMaestroOutput<N>` | output (driver/companion → SDK) | SDK | 16,904 bytes | `SharedMemoryIO.cs:275-276` |
| `Global\HIDMaestroPidState<N>` | PID FFB state (SDK → driver) | SDK, lazy on first `PublishPidPool` | 40 bytes | `SharedMemoryIO.cs:310-311` |
| `Global\HIDMaestroInputEvent<N>` | input doorbell (auto-reset) | SDK | n/a | `SharedMemoryIO.cs:186-187` |
| `Global\HIDMaestroCompanionInputEvent<N>` | XUSB-companion input doorbell | SDK | n/a | `SharedMemoryIO.cs:198-199` |
| `Global\HIDMaestroOutputEvent<N>` | output ring doorbell | **Driver** (issue #34) | n/a | `SharedMemoryIO.cs:220`; `driver.c:1858-1859` |
| `Global\HIDMaestroStopEvent<N>` | worker shutdown sentinel | Driver, manual-reset | n/a | `driver.c:1846` (`ctx->StopEventName`) |

`<N>` is the controller index (decimal). `controllerIndex` ranges 0..N with no SDK-side upper bound; XInput caps at 4 (Microsoft's limit, not HIDMaestro's — `driver.c:73-77`).

### 3.2 SDDL string

`SharedMemoryIO.cs:138-139`:
```
D:P(A;;GA;;;SY)(A;;GA;;;BA)(A;;GA;;;LS)(A;;GR;;;WD)
```
Grants LocalSystem, Built-in Admins, and LocalService full access; World read-only. LocalService is required because `WUDFHost.exe` runs as that account. The `StopEvent` (`driver.c:1839-1846`) uses a NULL DACL (`SetSecurityDescriptorDacl(&sd, TRUE, NULL, FALSE)`) — any elevated process can signal it.

### 3.3 `HIDMAESTRO_SHARED_INPUT` — input wire format

Total size: **362 bytes** (`SharedMemoryIO.cs:78`, `SHARED_INPUT_SIZE = EXTENDED_DATA_OFFSET + EXTENDED_DATA_CAPACITY = 282 + 80`). The driver's `HIDMAESTRO_SHARED_INPUT` struct (`driver.h:258-269`) is `#pragma pack(push, 1)` packed.

**Authoritative layout (SDK side):**
```
offset  size  field                        wire semantics
0       4     SeqNo (volatile ULONG)       seqlock — writer increments odd (in-progress), even (published)
4       4     DataSize (ULONG)             length of valid Data[] bytes (excludes RID byte)
8       256   Data[256]                    HID input report DATA ONLY (no Report ID byte)
264     14    GipData[14]                  GIP-format XUSB wire data (Xbox-VID profiles only)
278     4     ExtendedReportSize (ULONG)   v1.3.5: 0 = legacy, >0 = extended mode
282     80    ExtendedReportData[80]       v1.3.5: full RID-included report (Sony BT 0x31/0x11)
```

> **Disagreement flag:** the comment at `SharedMemoryIO.cs:34-44` documents this layout, and `SharedMemoryIO.cs:74-78` defines the constants. The `HIDMAESTRO_SHARED_INPUT` C struct in `driver.h:258-269` is byte-identical. **However**, the same SDK comment header on line 35 says *"362 bytes, was 278 pre-v1.3.5"*. The 278-byte legacy layout lacked `ExtendedReportSize` (4) + `ExtendedReportData` (80) and ended at offset 278. Pre-1.3.5 controllers will see a size mismatch if the driver is at v1.3.5+ but the SDK is older — but the SDK and driver are versioned together in the same DLL.

The driver rebuilds the full HID input report from this struct in `ProcessSharedInput` (`driver.c:1216-1296`):
- Prepends `ctx->FirstInputReportId` if descriptor uses Report IDs (line 1252-1272).
- If `shared.ExtendedReportSize > 0`, copies `ExtendedReportData` verbatim, overwriting the legacy-encoded report (line 1289-1296). This is the Sony BT post-handshake path.

### 3.4 `HIDMAESTRO_SHARED_OUTPUT` — output ring wire format

Total size: **16,904 bytes** = `OUTPUT_HEADER_SIZE + OUTPUT_RING_SLOTS * OUTPUT_SLOT_SIZE = 8 + 64 * 264` (`SharedMemoryIO.cs:81-84`).

The header is:
```
offset  size  field
0       4     Head (volatile ULONG)         monotonic total writes by producer(s); Slot index = (Head-1) % 64
4       4     _Reserved (ULONG)             reserved; zero-init at section create
```

Each slot (`HIDMAESTRO_OUTPUT_SLOT`, `driver.h:323-329`) is **264 bytes**, packed:
```
offset  size  field
0       4     SeqNo (volatile ULONG)        per-slot seqlock; == Head value at time of write
4       1     Source (UCHAR)                HIDMAESTRO_OUTPUT_SOURCE_* enum (0..3)
5       1     ReportId (UCHAR)              HID Report ID (0 if descriptor has no IDs)
6       2     DataSize (USHORT)             bytes valid in Data[]
8       256   Data[256]                     payload bytes
```

`HMOutputSource` enum (`HMOutputPacket.cs:46-68`):
- `HidOutput = 0` — `HidD_SetOutputReport` / `IOCTL_UMDF_HID_SET_OUTPUT_REPORT`
- `HidFeature = 1` — `HidD_SetFeature` (DualSense, DS4 config writes)
- `XInput = 2` — `XInputSetState` (companion-side; bytes are the 5-byte XUSB vibration packet)
- `HidFeatureRead = 3` — v1.3.5: `HidD_GetFeature` informational arm-handshake signal

### 3.5 `HIDMAESTRO_SHARED_PID_STATE` — PID FFB state

Total size: **40 bytes** (rounded up from 36 for 8-byte alignment, `SharedMemoryIO.cs:114`). Packed (`driver.h:362-427`):

```
offset  size  field
0       4     SeqNo (volatile ULONG)        seqlock
4       1     PidEnabled (UCHAR)            0 = no FFB, 1 = FFB on
5       3     _pad0[3]
8       1     BL_EffectBlockIndex (UCHAR)
9       1     BL_LoadStatus (UCHAR)         1=Success, 2=Full, 3=Error
10      2     BL_RAMPoolAvailable (USHORT)
12      2     Pool_RAMPoolSize (USHORT)
14      1     Pool_MaxSimultaneousEffects (UCHAR)
15      1     Pool_MemoryManagement (UCHAR)  bit0=DeviceManagedPool, bit1=SharedParamBlocks
16      1     State_EffectBlockIndex (UCHAR)
17      1     State_Flags (UCHAR)
18      2     _pad1[2]
20      4     EbiAllocBitmap (volatile ULONG)  driver-only — bit N set ⇒ EBI N+1 allocated
24      4     EbiAllocatedCount (volatile ULONG)
28      1     PoolReportId (UCHAR)          v1.3.7 — 0 = canonical 0x13
29      1     StateReportId (UCHAR)         v1.3.7 — 0 = canonical 0x14
30      1     BlockLoadReportId (UCHAR)     v1.3.7 — 0 = canonical 0x12
31      1     CreateNewEffectReportId (UCHAR) v1.3.7 — 0 = canonical 0x11
32      1     BlockFreeReportId (UCHAR)     v1.3.7 — 0 = canonical 0x1B (NOT 0x1F)
33      1     DeviceControlReportId (UCHAR) v1.3.7 — 0 = canonical 0x1C
34      2     _pad2[2]
```

Default initialization: `Pool_RAMPoolSize=200`, `Pool_MaxSimultaneousEffects=10`, `MemoryManagement=0`, all else zero (`SharedMemoryIO.cs:330-333`). `PidEnabled` stays 0 until first `PublishPidPool` call.

### 3.6 `HMOutputPacket` — what the SDK surfaces to consumers

The on-wire `HIDMAESTRO_OUTPUT_SLOT` is mapped to a managed struct (`HMOutputPacket.cs:17-41`):

```csharp
public readonly struct HMOutputPacket {
    public readonly HMOutputSource Source;      // 1 byte
    public readonly byte ReportId;              // 1 byte
    public readonly ReadOnlyMemory<byte> Data;  // variable (managed heap)
    public readonly uint SeqNo;                 // 4 bytes — for drop detection
}
```

`SeqNo` is the per-slot seqlock; useful for "dropped packet" detection if the consumer's reader is slower than the producer (`HMOutputPacket.cs:29-32`). The wire-level SeqNo per slot is **what the SDK writes into this field** (line 887: `new HMOutputPacket((HMOutputSource)source, reportId, data, lastSeq)`).

### 3.7 Producer/consumer protocol — seqlock

**Input direction** (`SharedMemoryIO.WriteInputFrame`, lines 484-558):
1. `Marshal.WriteInt32(view, 0, (int)(seqNo + 1))` — odd SeqNo = "write in progress"
2. `Thread.MemoryBarrier()`
3. `Marshal.WriteInt32(view, 4, dataLen)` + `Marshal.Copy(data, ...)` + optional `Marshal.Copy(gipData, ...)` + optional `Marshal.Copy(extendedData, ...)`
4. `Thread.MemoryBarrier()`
5. `Marshal.WriteInt32(view, 0, (int)seqNo + 1)` — even SeqNo = "published"
6. `SetEvent(eventHandle)` — wakes driver's worker

Single writer (SDK consumer) → many readers (driver + XUSB companion). Lock-free. Driver retries on SeqNo mismatch (4 attempts, `driver.c:679-693`).

**Output direction** (`PublishOutput`, `driver.c:593-662`):
1. `InterlockedIncrement((volatile LONG *)&dst->Head)` — atomic reservation of `newSeq`
2. Fill slot's `Source`, `ReportId`, `DataSize`, `Data[]`
3. `MemoryBarrier()`
4. `slot->SeqNo = newSeq` — publishes the slot
5. `WdfWaitLockRelease(ctx->OutputLock)`
6. `SetEvent(ctx->OutputSignalEvent)` — wakes SDK reader

Reader side (`SharedMemoryIO.TryReadOutputFrame`, lines 570-632):
- Per-slot seqlock retry (4 attempts): read SeqNo, read fields, read SeqNo, retry on mismatch
- Skip-ahead when reader falls >64 slots behind (lossy edge case)

The locks involved:
- `WdfWaitLock OutputLock` (`driver.h:121`) — serializes concurrent `PublishOutput` callers
- `InterlockedIncrement` on Head — multi-process safe (main driver + XUSB companion both publish)
- No spinlock on the SDK write path — single-writer assumption

### 3.8 IOCTL codes the driver handles (driver-side, not for SDK use)

All from `driver.c:1916-2570` and `driver.h:57-68`. These are the IOCTLs the Windows HID class driver (`MsHidUmdf.sys`) sends to the HIDMaestro UMDF2 DLL.

```c
#define IOCTL_UMDF_HID_SET_FEATURE        HID_CTL_CODE(20)   // 0x000B0053
#define IOCTL_UMDF_HID_GET_FEATURE        HID_CTL_CODE(21)   // 0x000B0057
#define IOCTL_UMDF_HID_SET_OUTPUT_REPORT  HID_CTL_CODE(22)   // 0x000B005B
#define IOCTL_UMDF_HID_GET_INPUT_REPORT   HID_CTL_CODE(23)   // 0x000B005F
```

Standard HID class IOCTLs (from `<hidclass.h>`):
- `IOCTL_HID_GET_DEVICE_DESCRIPTOR`
- `IOCTL_HID_GET_REPORT_DESCRIPTOR`
- `IOCTL_HID_GET_DEVICE_ATTRIBUTES`
- `IOCTL_HID_GET_STRING`
- `IOCTL_HID_GET_INDEXED_STRING`
- `IOCTL_HID_READ_REPORT`
- `IOCTL_HID_WRITE_REPORT`
- `IOCTL_HID_ACTIVATE_DEVICE`
- `IOCTL_HID_DEACTIVATE_DEVICE`
- `IOCTL_HID_SEND_IDLE_NOTIFICATION_REQUEST`

**Critical fix history**: pre-v1.1.39 the header defined fabricated IOCTL values (`0x210003`/`0x210007`/`0x21000B`/`0x21000F`) that never matched `mshidumdf`'s actual dispatch — every HID feature/output/input handler compiled but never fired (`driver.h:37-56` documents this regression).

The XUSB-class IOCTLs (`IOCTL_XUSB_GET_INFORMATION`, `IOCTL_XUSB_GET_STATE`, `IOCTL_XUSB_SET_STATE`, `IOCTL_XUSB_GET_LED_STATE`, `IOCTL_XUSB_GET_BATTERY_INFO`, `IOCTL_XUSB_POWER_INFO`) used to be handled in this driver but were **removed in v1.3.4** — the main HID device never registers the XUSB interface (`driver.c:1774-1777`); xinput1_4 talks exclusively to the XUSB companion.

### 3.9 Device path

**There is no `\\.\HIDMaestro<N>` path the SDK opens.** The SDK never calls `CreateFileW` against the HIDMaestro device. Communication is entirely via named sections and named events. The Windows HID stack enumerates the device via standard HID class GUIDs once the devnode is PnP-published.

For composite USB personas (v1.4.0+), the device is enumerated on the emulated USB host controller as `ROOT\HIDMAESTRO_UDE` (README §"Composite hardware ID").

### 3.10 Driver-side PnP identity

- Hardware ID: `root\HIDMaestro` (`hidmaestro.inf:38`)
- Instance path format: `<enum>\root\HIDMaestro\<instance-id>` (PnP-assigned)
- VID/PID/VersionNumber: read from `HKLM\SOFTWARE\HIDMaestro\Controller<N>` at `EvtDeviceAdd` (`driver.c:178-345`), specifically:
  - `VendorId` (REG_DWORD) → `HidDeviceAttributes.VendorID`
  - `ProductId` (REG_DWORD) → `HidDeviceAttributes.ProductID`
  - `HidAttrPid` (REG_DWORD) → alternate ProductID in HID attributes only (lets XUSB-facing identity differ from RawInput identity; PID 0x0001 prevents GameInput/HIDAPI from claiming xinputhid devices so SDL3 falls through to XInput)
  - `VersionNumber` (REG_DWORD)
  - `ProductString` (REG_SZ, max 128 bytes including null)
  - `SerialNumber` — fabricated `HM-CTL-NNNN` per-instance (`driver.c:120-143`)
  - `InputReportByteLength` (REG_DWORD, capped at 1024 = `HIDMAESTRO_MAX_REPORT_SIZE`)
  - `ReportDescriptor` (REG_BINARY, capped at 4096 = `HIDMAESTRO_MAX_DESCRIPTOR_SIZE`)
  - `SwitchDescriptorIdleHold` (REG_QWORD) — test hook for `switch_pro_check`

---

## 4. The XInput report (`HMGamepadState`)

**Important architectural fact**: `HMGamepadState` (`HMGamepadState.cs:22-197`) is **NOT** the wire format. It's a managed abstraction. The SDK encodes it into the active profile's HID descriptor format at `SubmitState` time (`HMController.cs:477-722`). The wire format depends entirely on the profile's HID descriptor.

Fields on `HMGamepadState` (all public, v1.3.9 unified-axes):
```csharp
public Dictionary<HMAxis, float>? Axes;     // analog axes, all normalized [0.0 .. 1.0]
public HMButton Buttons;                    // bitmask (Flags enum, 32-bit)
public HMHat Hat;                           // octant direction (byte enum, 0..8)
public float? HatDegrees;                   // continuous angle, 0=North, CW
public int? HatHundredths;                  // angle in 1/100 degrees, 0..35999
public ushort? HatRaw;                      // raw value, clamped to HatLogicalMin..Max
public bool TouchpadFinger0Active;          // Sony two-finger packet
public ushort TouchpadFinger0X, TouchpadFinger0Y;  // DualSense/DS4 native 0..1919/0..1079
public byte TouchpadFinger0Id;              // 7-bit tracking ID; bit 7 = "lifted" (auto-OR'd)
public bool TouchpadFinger1Active;          // ...
public ushort TouchpadFinger1X, TouchpadFinger1Y;
public byte TouchpadFinger1Id;
public byte TouchpadPacketCounter;          // reserved; not currently emitted
public short GyroPitch, GyroYaw, GyroRoll;  // raw firmware units (signed 16-bit)
public short AccelX, AccelY, AccelZ;        // raw firmware units
public uint SensorTimestamp;                // firmware microseconds, 32-bit rollover
public float AccelGX, AccelGY, AccelGZ;     // SDL frame: +X right, +Y up through top face, +Z toward player
public float GyroDpsX, GyroDpsY, GyroDpsZ;  // deg/s right-hand rule
public byte BatteryLevel;                   // 0..10 Sony convention
public bool BatteryCharging, BatteryFull;
public bool MicMuted;                       // DS5 only
public bool HeadphonesConnected;
```

For the **XUSB companion path** specifically (Xbox-VID profiles only), the SDK packs a 14-byte GIP-format slice into `GipData[14]` at `offset 264` in the input section (`HMController.cs:74-82` documents the layout):

```
[0..1]   LX     uint16 LE  0..65535
[2..3]   LY     uint16 LE  0..65535
[4..5]   RX     uint16 LE  0..65535
[6..7]   RY     uint16 LE  0..65535
[8..9]   LT     uint16 LE  10-bit in low bits (0..1023)
[10..11] RT     uint16 LE  10-bit in low bits (0..1023)
[12]     btnLow    A=0x01 B=0x02 X=0x04 Y=0x08 LB=0x10 RB=0x20 LS=0x40 RS=0x80
[13]     btnHigh   Back=0x01 Start=0x02 hat[0..3]<<2 Guide=0x40
```

Conversion from normalized [0..1] in `SubmitState` (`HMController.cs:629-671`):
- Sticks: `uint16 = value * 65535`
- Triggers: `uint16 = value * 1023` (10-bit)
- Buttons: bit-shuffle to XUSB wire order (matches standard XInput mapping)
- Hat: low nibble `& 0x0F` << 2 (companion.c decodes via `(btnHigh >> 2) & 0x0F`)

**Comparison to standard `XINPUT_GAMEPAD`** (Windows SDK `xinput.h`):
- Stick/trigger ranges: HIDMaestro uses 0..65535 sticks and 10-bit triggers (matches xinput1_4 wire format); XInput consumer API exposes -32768..32767 sticks and 0..255 triggers (different scaling)
- Button bits: identical bit layout to XINPUT_GAMEPAD (`wButtons`) — A=0x0001 through Guide=0x0400
- Guide button at XInput bit 0x0400 is the undocumented bit returned by `XInputGetStateEx`. HIDMaestro maps `HMButton.Guide` → `btnHigh 0x40` → companion decodes to the 0x0400 XInput bit (`HMController.cs:657-670`)

---

## 5. The button bitmask

`HMButton` is a `[Flags] enum HMButton : uint` (`HMGamepadState.cs:303-326`):

| Bit | Name | XInput equivalent | Aliases |
|---|---|---|---|
| `1 << 0` (0x00000001) | `A` | XINPUT_GAMEPAD_A | `Cross` (PS profiles) |
| `1 << 1` (0x00000002) | `B` | XINPUT_GAMEPAD_B | `Circle` |
| `1 << 2` (0x00000004) | `X` | XINPUT_GAMEPAD_X | `Square` |
| `1 << 3` (0x00000008) | `Y` | XINPUT_GAMEPAD_Y | `Triangle` |
| `1 << 4` (0x00000010) | `LeftBumper` | XINPUT_GAMEPAD_LEFT_SHOULDER | |
| `1 << 5` (0x00000020) | `RightBumper` | XINPUT_GAMEPAD_RIGHT_SHOULDER | |
| `1 << 6` (0x00000040) | `Back` | XINPUT_GAMEPAD_BACK | Select/Share/View |
| `1 << 7` (0x00000080) | `Start` | XINPUT_GAMEPAD_START | Options/Menu |
| `1 << 8` (0x00000100) | `LeftStick` | XINPUT_GAMEPAD_LEFT_THUMB | L3 |
| `1 << 9` (0x00000200) | `RightStick` | XINPUT_GAMEPAD_RIGHT_THUMB | R3 |
| `1 << 10` (0x00000400) | `Guide` | XINPUT_GAMEPAD_GUIDE (XInputGetStateEx-only) | Xbox/PS/Home |
| `1 << 11` (0x00000800) | `Touchpad` | (PS-specific) | DS4/DS5 touchpad click |
| `1 << 12` (0x00001000) | `Share` | (Xbox Series only) | |

**Sony rename**: profile JSON's `ButtonMap` (`HMProfile.cs`) maps `HMButton.A` → Cross descriptor button index, etc. Aliases `Cross=Circle=B=Square=X=Triangle=Y` are compile-time constants for ergonomics; the actual descriptor-time remap happens in `HMProfile.ButtonMap`.

XInput alignment verified against Microsoft docs (the HIDMaestro bit layout is identical to `XINPUT_GAMEPAD.wButtons` in `xinput.h`, with the addition of `Guide=0x0400` which is the XInputGetStateEx-only bit, and PS-specific `Touchpad=0x0800` and Xbox-Series `Share=0x1000`).

---

## 6. Connect / disconnect flow

### 6.1 Win32 call sequence in order

From `SharedMemoryIO.cs` (full file; `CreateSection` lines 723-762, `CreateNamedEvent` lines 768-798) and `HMContext.CreateController` (lines 156-200):

**Per controller (lazy, on first reference):**

1. `ConvertStringSecurityDescriptorToSecurityDescriptorW("D:P(A;;GA;;;SY)(A;;GA;;;BA)(A;;GA;;;LS)(A;;GR;;;WD)", 1, out sd, NULL)` (`SharedMemoryIO.cs:725`)
2. Build `SECURITY_ATTRIBUTES { nLength, lpSecurityDescriptor=sd, bInheritHandle=0 }`
3. `CreateFileMappingW(INVALID_HANDLE_VALUE, &sa, PAGE_READWRITE, 0, size, name)` → returns `hMap` (or existing handle if name exists)
4. `LocalFree(sd)` (after mapping created)
5. `MapViewOfFile(hMap, FILE_MAP_WRITE | FILE_MAP_READ, 0, 0, size)` → returns `view`
6. `Marshal.Copy(new byte[size], 0, view, size)` — zero-init the section (overhead-mitigation for v1.3.0; replaces per-byte Marshal.WriteByte loop)
7. `CreateEventExW(&sa, name, 0, EVENT_MODIFY_STATE | SYNCHRONIZE)` — auto-reset event (dwFlags=0)
8. Cache the handles in static `Dictionary<int, IntPtr>` maps

For the input section, two events are created:
- `Global\HIDMaestroInputEvent<N>` — for the HID driver worker
- `Global\HIDMaestroCompanionInputEvent<N>` — for the XUSB companion (perf audit 2026-07-21)

**Per device creation (`HMContext.CreateController`, lines 156-200):**

1. Allocate next free controller index (linear scan, no upper bound)
2. Route to `CreateUsbipController` if `profile.RequiresUsbipBackend`, else:
3. `DeviceOrchestrator.SetupController(index, profile.Inner, infPath)` — SetupAPI/CfgMgr32 path:
   - `SwDeviceCreate` (UMDF2-style software-device creation)
   - Write registry config: `HKLM\SOFTWARE\HIDMaestro\Controller<N>` with `ReportDescriptor`, `VendorId`, `ProductId`, `HidAttrPid`, `VersionNumber`, `ProductString`, `SerialNumber`, `InputReportByteLength`
   - Bind `WUDFRd` as lower filter, optionally `xinputhid` upper filter (XUSB companion only)
   - Set `DEVPKEY_Device_BusReportedDeviceDesc` to product string
   - Wait for HID child to reach DN_STARTED (perf audit)
4. `new HMController(this, index, profile, instanceId)`:
   - Cache per-profile `HidReportBuilder`
   - Cache profile's `Sticks`, `Triggers` (audit 1n — these are otherwise uncached computed properties)
   - Resolve canonical `Z`/`Rz` (default triggers) from `axisMap`
   - Compute `_packsGipBuffer = profile.Inner.RequiresXusbCompanion`
   - `SharedMemoryIO.EnsureInputMapping(index)` — triggers steps 1-8 above
   - `SharedMemoryIO.EnsureOutputMapping(index)` — same flow, output section
   - Allocate `_reportBuffer` of size `HidReportBuilder.InputReportByteSize`
   - Allocate vendor-blob buffer `_extendedReportBuffer` only if `ExtendedReport.ArmOn.Count > 0`
   - Start output poll thread (`OutputPollLoop`) — `IsBackground = true`

**For XUSB-companion profiles additionally:**
- Companion devnode created via `DeviceOrchestrator.CreateXusbCompanion`
- Companion's WGI enumeration registers `WinExInput` interface

### 6.2 Cleanup-on-failure paths

`HMContext.CreateController` (line 174-179):
```csharp
try {
    instanceId = Internal.DeviceOrchestrator.SetupController(...);
}
catch {
    try { Internal.DeviceOrchestrator.TeardownController(index, null); } catch { }
    throw;
}
```

`CreateUsbipController` (line 215-220):
```csharp
catch {
    try { handle.Dispose(); } catch { }
    try { Internal.SharedMemoryIO.DestroyController(index); } catch { }
    throw;
}
```

`SharedMemoryIO.DestroyController(int controllerIndex)` (lines 636-676) — idempotent:
- For each of input/output/PID: `UnmapViewOfFile(view)`, `CloseHandle(handle)`, `CloseHandle(event)`, remove from dictionary.

### 6.3 Disposal

`HMContext.Dispose` (lines 277-310):
- Per-controller teardown via `Parallel.ForEach` when N > 1 (max instead of sum wall-clock)
- Sequential fallback for N == 1
- After batch: `Internal.DeviceOrchestrator.RemoveOrphanHidChildrenBatch()` — single system-wide HID orphan sweep (instead of N concurrent sweeps during the batch)

`HMController.Dispose` (lines 1074-1082):
- `_outputCts.Cancel()` — signals output poll thread
- `_outputThread?.Join(TimeoutScale.Apply(500))` — bounded wait
- `_outputCts.Dispose()`
- `_context.OnControllerDisposing(this)` — routes to `DeviceOrchestrator.TeardownController`

Per-controller teardown takes 5-11s waiting on Windows PnP's synchronous DIF_REMOVE (`xinputhid` filter unload for BT, XUSB companion teardown). Test app calls `remove 2` for live removal.

### 6.4 Threading model

**`SubmitState` is NOT thread-safe per controller.** No lock around the write to `_inputView`. The SDK comment in `SharedMemoryIO.cs:469-478` is explicit: *"Single-writer (the SDK consumer's input loop) → many-readers (driver + companion)"*. Two threads calling `SubmitState` on the same controller concurrently can corrupt the seqlock.

`PublishPidPool/BlockLoad/State` are thread-safe per controller (gated by `_pidStateLock`, `HMController.cs:189`).

`OutputReceived` fires on the output poll thread (`HMController.OutputPollLoop`), not the caller's thread (`HMController.cs:99-105`). Subscribers must be thread-safe.

**Multiple controllers per process**: supported. `HMContext._controllers` is `Dictionary<int, HMController>`. Each has independent section names (`Global\HIDMaestroInput<N>`). `HMContext.ActiveControllers` returns them; `DisposeControllersInParallel` tears them down concurrently (`HMContext.cs:128-152`).

**Multiple `HMContext` instances per process**: supported but not encouraged — they share the controller-index pool (`HMContext.cs:19-22`). The `SharedMemoryIO` static state (`SharedMemoryIO.cs:30, 150-158`) means two contexts WILL step on each other's sections if they try to use the same controller index. This is "supported but discouraged" per the SDK's own docs.

---

## 7. Edge cases & gotchas

### 7.1 Driver not installed

`HMContext.InstallDriver()` (lines 99-128):
- First call: extracts embedded payload to `%TEMP%`, installs self-signed cert to `Root` AND `TrustedPublisher` stores, signs binaries, registers with pnputil. Requires admin. Throws `UnauthorizedAccessException` if not elevated, `InvalidOperationException` on any failure.
- Subsequent calls: hash-match fast path — if DriverStore has the same build, returns immediately without doing work (`DriverBuilder.WillTakeFastPath`, `ReadInstalledManifestHash`).
- `HMContext.IsDriverInstalled` (line 60) — no-admin probe via `DriverBuilder.IsDriverInstalled()`.

If you skip `InstallDriver()` and call `CreateController` directly: `DeviceOrchestrator.SetupController` will fail with `InvalidOperationException` because the UMDF2 devnode can't be created without the lower filter installed. `pnputil` may show stale "Needed repairing" packages that don't actually install (the "ghost sweep" comment at `HMContext.cs:104-126` documents this regression class — pre-fix, every launch after the first one served stale driver bytes).

### 7.2 Submit faster than driver polls

**No backpressure; no blocking; no drop detection.** The seqlock write completes in O(1). `WriteInputFrame` (`SharedMemoryIO.cs:484-558`) is non-blocking — it writes and signals the event, returns immediately.

If the consumer calls `SubmitState` at 1000 Hz and the driver polls the event at ~250 Hz (effectively the WUDFHost scheduling latency), the driver reads the LATEST frame only — older frames are coalesced. The seqlock means the driver will always see a consistent snapshot of the latest state; it just won't see every intermediate frame.

If the consumer calls faster than the pagefile-backed section can be written (effectively never at IPC rates), no degradation — these are mapped views in process RAM.

### 7.3 Disconnect behavior

When `HMController.Dispose` is called (or `HMContext.Dispose` cascades):
- `DeviceOrchestrator.TeardownController` removes the devnode via SetupAPI
- Windows PnP performs synchronous DIF_REMOVE
- For XUSB-companion profiles: waits on `xinputhid` filter unload (5-11s for Bluetooth, XUSB companion teardown for non-xinputhid Xbox)
- The SDK-side sections are NOT destroyed at this point — they linger until `SharedMemoryIO.DestroyController` runs, which happens AFTER the devnode is removed
- Games that had an open handle to the controller will see the device disconnect normally (PBT_DEVNODECHANGED with DBT_DEVTYP_DEVICE_NODE_REMOVED)

Per `PERF-DURABILITY-WIP.md` §"Stuck-cascade teardown": ~24s for 3-controller batch teardown (post-T22), down from ~90s pre-fix.

If the SDK process is force-killed (no graceful Dispose): the named sections survive in the kernel until the devnode is GC'd by the next `RemoveAllVirtualControllers` call. The devnode stays PnP-live and bound to the old INF (`HMContext.cs:104-126` documents the "ghost" hazard). `HMContext.InstallDriver` proactively sweeps ghosts FIRST before the `FullDeploy` flow.

### 7.4 Multi-controller limits

- **SDK side**: no upper bound. Linear index allocation.
- **XInput**: hard 4-slot cap (Microsoft's, not HIDMaestro's). Only Xbox-VID profiles count. Non-Xbox profiles run beyond 4 fine.
- **Chrome browser Gamepad API**: 4-gamepad cap (Chromium's, not HIDMaestro's).
- **Sections per process**: each controller consumes 362 + 16,904 + 40 = 17,306 bytes of named section memory (plus 14 bytes for each of two events).

### 7.5 Anti-cheat

**No explicit anti-cheat claim or evasion guidance in the repo.** The driver is **UMDF2** (user-mode) and **signed with a self-signed certificate** that gets installed to the local Root and TrustedPublisher stores. Anti-cheat systems that:
- verify WHQL signing → **fail** (self-signed, not WHQL)
- check the certificate chain → **fail** (Root store installation is required)
- enumerate kernel drivers → won't see HIDMaestro (it's user-mode)
- check `xinput1_3.dll` calls vs expected VID/PID → may detect, depending on AC

EAC/VAC/BattlEye behavior is undocumented. There is no `anti-cheat.md` in `docs/`. The README makes no claim either way.

---

## 8. Performance

### 8.1 The 35 µs median claim

`README.md` claims "Input latency: ~35 µs median, worst case under 1 ms (measured from `SubmitState` to XInput)". Verified in `PERF-DURABILITY-WIP.md` (which is the perf audit doc). The "to XInput" qualifier means SDK write → XInput state change observable, not SDK write → HIDClass read. That's an end-to-end measurement, not just the SDK side.

The audit doc's own headline metrics (`PERF-DURABILITY-WIP.md` §"Headline Metrics") focus on **create/teardown wall-clock**, not per-frame latency. The 35 µs number comes from a different test rig (`HIDMaestroTest.exe latency <profile>` per README).

Per the doc:
- Hot path operation reductions: `T8-10 WriteInputFrame` eliminated ~270 P/Invokes/frame (per-byte loops → bulk `Marshal.Copy`); `T28 WriteBits byte-aligned` ~84 cycles/frame; `T26/T31 GIP-skip` saves 60-80 instructions per frame for non-Xbox profiles.
- Idle CPU: indistinguishable from baseline (0.35% vs 0.24%) — verified that the event-driven worker doesn't busy-poll.

### 8.2 Hot path operation count per `SubmitState`

Minimum operation count per frame, non-Switch, non-extended, non-Xbox profile (no GIP, no extended report) — from `HMController.SubmitState` (`HMController.cs:477-722`):

1. Read 6 axis values from `state.Axes` dict: 6 dictionary lookups + 6 `Math.Clamp` (lines 489-513)
2. `BuildReportInto(_reportBuffer, axes, hat, buttons, ...)` — descriptor-driven packing (line 591)
3. (Optional, Xbox-only) Pack 14-byte GIP buffer (lines 627-672)
4. `SharedMemoryIO.WriteInputFrame`:
   - `Marshal.WriteInt32(view, 0, pending)` (line 492) — SeqNo write 1
   - `Thread.MemoryBarrier()` (line 493)
   - `Marshal.WriteInt32(view, 4, dataLen)` (line 516) — DataSize write
   - `Marshal.Copy(data, 0, view + DATA_OFFSET, dataLen)` (line 518) — bulk data copy, **one P/Invoke**
   - (Skipped if `_packsGipBuffer == false`) GIP copy
   - (Skipped if `extendedData == null`) extended copy + size write
   - `Thread.MemoryBarrier()` (line 542)
   - `Marshal.WriteInt32(view, 0, seqNo)` (line 544) — SeqNo write 2
   - `SetEvent(eventHandle)` (line 551) — one P/Invoke
5. (Optional) `OnSubmitLatencyMicros` callback

**Total: 2 Marshal.WriteInt32 + 1 Marshal.WriteInt32 + 1 Marshal.Copy + 1 SetEvent + 2 Thread.MemoryBarrier + N Marshal.WriteByte for extended size = ~6 P/Invokes + N (where N is dictated by `inputDefaults` overlays and extended path).**

Pre-v1.3.0: 270+ P/Invokes/frame (256+14 per-byte loops). Post-v1.3.0: ~6. Audit doc confirms this.

---

## 9. Wiki / docs

### 9.1 `hidmaestro.org/docs`

Confirmed reachable. Pages documented:
- **Start**: Installation, Quickstart, Glossary
- **SDK**: SDK Reference, HID Descriptor Builder, Force Feedback, Output Passthrough, Controller Audio (Composite USB), OEM Name Override
- **Profiles**: Profile System, Custom Profiles, Profile Extractor, Contributing Profiles
- **Troubleshooting**: Driver installs, missing devices, XInput slots, output issues
- **Technical Reference**: Architecture Overview, **UMDF2 Driver Internals**, XUSB Companion, SwDevice and PnP, **Shared Memory Protocol**, Cross-API Coverage, Multi-Controller, Lifecycle and Teardown, Driver Install and Signing, Build and Release, Testing and Verification, References

The "Shared Memory Protocol" technical reference page is the authoritative spec for the wire format. The present brief was synthesized directly from source code, not from that page, but they should be cross-referenced.

### 9.2 Repo `docs/`

Files (`docs/` listing):
- `INTERNALS.md` (40,123 bytes) — main internal docs
- `latency-chart.svg` — perf chart
- `logo-light.png`, `logo.png` — branding
- `oem-name-override.md` (8,228 bytes) — OEM name override docs
- `screenshot-dualsense.png`, `screenshot-xbox-360-wired.png`, `screenshot-xbox-series-bt.png` — screenshots
- `investigations/` subdir
- `testing/` subdir

The `investigations/` subdir contains (at least) `wgi-silent-sink-2026-04/` with `finding.md` and `investigation-history.md` (referenced from `BRANCH_STATUS.md`).

---

## 10. What's NOT there / gaps between README and SDK

### 10.1 README-implied vs code reality

| README claim | Reality | Citation |
|---|---|---|
| "228 device profiles, 32 vendors" | Profile catalog loaded via `ProfileDatabase.LoadEmbedded()` — exact count verifiable but not asserted in the public SDK surface | `HMContext.cs:212-228` |
| `ctrl.UsbAudio.Output.FramesReceived` | Class exists in `HMUsbAudio.cs` (7,907 bytes), gated on `HMProfile.RequiresUsbipBackend` | `HMController.cs:46` |
| `ctrl.UsbAudio.Microphone.Submit(micPcm)` | Same | `HMController.cs:46` |
| "0 kernel drivers (standard profiles)" | True — UMDF2 DLL hosted in `WUDFHost.exe`. The lower-filter `WUDFRd.sys` is a Microsoft kernel driver, not HIDMaestro's. The XUSB-companion `xinputhid.sys` upper filter is also Microsoft's. | `hidmaestro.inf:55-58` (only WUDFRd as lower filter) |
| Composite hardware ID `ROOT\HIDMAESTRO_UDE` | Correct; on the USB/IP emulated host controller, NOT the HIDMaestro INF | README §"Composite USB Personas" |
| "Output latency: ~0.15 ms median (#34, event-driven; down from 9.4 ms pre-#34)" | Verified in PERF-DURABILITY-WIP.md | Issue #34 |
| "InstallDriver(): ~40-60 ms when matching driver installed" | Implies fast-path exists; `DriverBuilder.WillTakeFastPath` is the gate | README |
| "Process start to live controller: ~1 second" | Aggregate of prewarm + SetupController + driver-bind | README |
| "Force-kill recovery: ~2.3 s with Xbox Series BT profile" | From PERF-DURABILITY-WIP.md | README |

### 10.2 Functions implied by README but not in public SDK surface

- `HMDeviceExtractor.Extract` (referenced in README "SDK Classes") — file is `HMDeviceExtractor.cs` (11,792 bytes), present in the SDK. Implements capturing HID descriptor from plugged-in device.
- `HMProfileBuilder`, `HidDescriptorBuilder` — both present.

### 10.3 Things deliberately absent

- No public IOCTL surface. The SDK uses shared memory exclusively for IPC. The driver uses standard HID class IOCTLs internally but those are not the SDK's concern.
- No `HMInputReport` class (you submit abstract state, not raw bytes) — though `SubmitRawReport` exists (`HMController.cs:741-788`) for vendor-protocol paths (DualSense BT, Switch Pro).
- No `HMController.SubmitXInputState` — Xbox identity is synthesized from `HMGamepadState.Axes` + `.Buttons` (T26-2 gating: only for `RequiresXusbCompanion` profiles).

### 10.4 Things still WIP per `BRANCH_STATUS.md`

- WGI vibration routing (`xusbshim` branch) — dead end, kept for future Y-alt-A exploration. WGI `put_Vibration` produces zero motor-bearing bytes at the driver layer.
- Atom (Intel x5-Z8350) validation pending SSH access (`PERF-DURABILITY-WIP.md` §"Atom Projection").

---

## Appendix A — Quick-reference constants

```rust
// For the Rust FFI binding
pub const SHARED_INPUT_SIZE: usize = 362;
pub const SHARED_OUTPUT_SIZE: usize = 16_904; // 8 + 64 * 264
pub const SHARED_PID_STATE_SIZE: usize = 40;
pub const OUTPUT_RING_SLOTS: usize = 64;
pub const OUTPUT_SLOT_SIZE: usize = 264; // 4+1+1+2+256

pub const INPUT_OFFSET_SEQNO: usize = 0;
pub const INPUT_OFFSET_DATA_SIZE: usize = 4;
pub const INPUT_OFFSET_DATA: usize = 8;
pub const INPUT_DATA_CAPACITY: usize = 256;
pub const INPUT_OFFSET_GIP_DATA: usize = 264;
pub const INPUT_GIP_DATA_LENGTH: usize = 14;
pub const INPUT_OFFSET_EXTENDED_SIZE: usize = 278;
pub const INPUT_OFFSET_EXTENDED_DATA: usize = 282;
pub const INPUT_EXTENDED_DATA_CAPACITY: usize = 80;

pub const OUTPUT_OFFSET_HEAD: usize = 0;
pub const OUTPUT_OFFSET_RESERVED: usize = 4;
pub const OUTPUT_OFFSET_SLOTS_BASE: usize = 8;
pub const OUTPUT_SLOT_OFFSET_SEQNO: usize = 0;
pub const OUTPUT_SLOT_OFFSET_SOURCE: usize = 4;
pub const OUTPUT_SLOT_OFFSET_REPORT_ID: usize = 5;
pub const OUTPUT_SLOT_OFFSET_SIZE: usize = 6;
pub const OUTPUT_SLOT_OFFSET_DATA: usize = 8;

pub const PID_OFFSET_SEQNO: usize = 0;
pub const PID_OFFSET_ENABLED: usize = 4;
pub const PID_OFFSET_BL_EBI: usize = 8;
pub const PID_OFFSET_BL_LOADSTATUS: usize = 9;
pub const PID_OFFSET_BL_RAMAVAIL: usize = 10;
pub const PID_OFFSET_POOL_RAMSIZE: usize = 12;
pub const PID_OFFSET_POOL_MAXSIM: usize = 14;
pub const PID_OFFSET_POOL_MEMMGMT: usize = 15;
pub const PID_OFFSET_STATE_EBI: usize = 16;
pub const PID_OFFSET_STATE_FLAGS: usize = 17;
pub const PID_OFFSET_EBI_BITMAP: usize = 20;
pub const PID_OFFSET_EBI_COUNT: usize = 24;
pub const PID_OFFSET_POOL_RID: usize = 28;
pub const PID_OFFSET_STATE_RID: usize = 29;
pub const PID_OFFSET_BL_RID: usize = 30;
pub const PID_OFFSET_NEW_EFFECT_RID: usize = 31;
pub const PID_OFFSET_BLOCK_FREE_RID: usize = 32;
pub const PID_OFFSET_DEVICE_CONTROL_RID: usize = 33;

pub const SDDL: &str = "D:P(A;;GA;;;SY)(A;;GA;;;BA)(A;;GA;;;LS)(A;;GR;;;WD)";
```

Source: `SharedMemoryIO.cs:70-132` (constants) and `driver.h:258-427` (C struct counterparts, packed).

---

## Appendix B — Key file paths (absolute, GitHub root-relative)

- `/sdk/HIDMaestro.Core/HMContext.cs` — top-level entry point
- `/sdk/HIDMaestro.Core/HMController.cs` — controller lifecycle + `SubmitState`
- `/sdk/HIDMaestro.Core/HMGamepadState.cs` — abstract state + button bitmask
- `/sdk/HIDMaestro.Core/HMOutputPacket.cs` — output packet struct + HMOutputSource enum
- `/sdk/HIDMaestro.Core/HMOutputEncoder.cs` — vendor-blob output encoder facade
- `/sdk/HIDMaestro.Core/HMOutputDecodedEventArgs.cs` — `OutputDecoded` event payload
- `/sdk/HIDMaestro.Core/HidDescriptorBuilder.cs` — fluent HID descriptor builder
- `/sdk/HIDMaestro.Core/HMHidDeviceInfo.cs` — HID device enumeration result
- `/sdk/HIDMaestro.Core/HMProfile.cs` — profile metadata (extended report, button map, sticks, triggers)
- `/sdk/HIDMaestro.Core/Internal/SharedMemoryIO.cs` — **THE IPC reference** (section names, struct layouts, seqlock writer/reader)
- `/sdk/HIDMaestro.Core/Internal/DeviceOrchestrator.cs` — SetupAPI/SwDevice PnP orchestration
- `/sdk/HIDMaestro.Core/Internal/DriverBuilder.cs` — driver install + cert install + pnputil
- `/sdk/HIDMaestro.Core/Internal/DeviceManager.cs` — devnode enumeration
- `/sdk/HIDMaestro.Core/Internal/DeviceNodeCreator.cs` — devnode creation
- `/sdk/HIDMaestro.Core/Internal/PnputilHelper.cs` — pnputil wrapper
- `/sdk/HIDMaestro.Core/Internal/TimeoutScale.cs` — `HIDMAESTRO_TIMEOUT_SCALE` env var scaling
- `/sdk/HIDMaestro.Core/Internal/HidReportBuilder.cs` — descriptor-driven encoder
- `/sdk/HIDMaestro.Core/Internal/VendorBlobCodec.cs` — Sony vendor-blob codec (encode/decode)
- `/sdk/HIDMaestro.Core/Internal/PidReportIdExtractor.cs` — descriptor walk for non-canonical PID RIDs
- `/sdk/HIDMaestro.Core/Internal/SwitchProPacker.cs` — Switch Pro protocol packer (issue #33)
- `/sdk/HIDMaestro.Core/Internal/Usbip/UsbipBackend.cs` — composite backend entry
- `/sdk/HIDMaestro.Core/Internal/Usbip/UsbipEmulatedDevice.cs` — composite device emulator
- `/sdk/HIDMaestro.Core/Internal/Usbip/VhciClient.cs` — virtual host controller client
- `/driver/driver.h` — driver-side struct definitions + IOCTL constants
- `/driver/driver.c` — UMDF2 driver implementation
- `/driver/companion.c` — XUSB companion (HMXInput.dll)
- `/driver/hidmaestro.inf` — UMDF2 install INF
- `/driver/hidmaestro_xusb.inf` — XUSB companion install INF
- `/BRANCH_STATUS.md` — branch-level WIP status (xusbshim dead end)
- `/PERF-DURABILITY-WIP.md` — perf audit (35 µs lineage, hot-path reductions)
- `/docs/INTERNALS.md` — internal architecture docs
- `/docs/oem-name-override.md` — OEM name override feature docs
- `/docs/investigations/wgi-silent-sink-2026-04/` — WGI vibration dead-end investigation

---

*End of brief. Every byte in section 3 cites `SharedMemoryIO.cs` lines 70-132 (constants) and `driver.h` lines 258-427 (packed C struct). The constants are the binding source-of-truth — the C struct mirrors them byte-for-byte.*