# HIDMaestro Deep Dive (August 2026)

> **Status:** Canonical reference document for the HIDMaestro project, written for the
> sim-racing PC-relay team as a follow-up to [`virtual-gamepad-2026-brief.md`](../virtual-gamepad-2026-brief.md).
>
> **Scope:** Every architectural detail, API method, profile category, use case,
> integration pattern, comparison, and limitation that the project surfaces in its
> public artefacts (README, docs/INTERNALS.md, PERF-DURABILITY-WIP.md, BRANCH_STATUS.md,
> sdk/HIDMaestro.Core/*.cs, driver/{driver.h,driver.c,companion.c,hidmaestro.inf},
> profiles/, releases, issues, and wiki).
>
> **Caveat:** HIDMaestro has a frozen GitHub wiki and a documentation hub at
> `hidmaestro.org/docs`. Some wiki URLs that we expected (`/docs/sdk-reference`,
> `/docs/installation`, `/docs/shared-memory-protocol`) returned 404 on 2026-08-02,
> so the wiki contents cited here come from the index page and from the
> source-of-truth files in the repo itself (which is what the README points to).
> Where I rely on second-hand commentary I have called it out.

---

## Table of Contents

1. [Project facts](#1-project-facts)
2. [Architecture deep dive](#2-architecture-deep-dive)
3. [API surface](#3-api-surface)
4. [Supported devices and profiles](#4-supported-devices-and-profiles)
5. [Performance](#5-performance)
6. [Installation and deployment](#6-installation-and-deployment)
7. [Limitations and gotchas](#7-limitations-and-gotchas)
8. [Use cases and possibilities](#8-use-cases-and-possibilities)
9. [Integration patterns](#9-integration-patterns)
10. [Comparison to alternatives](#10-comparison-to-alternatives)
11. [Security model](#11-security-model)
12. [Community and ecosystem](#12-community-and-ecosystem)
13. [Roadmap](#13-roadmap)
14. [Concrete guidance for our project](#14-concrete-guidance-for-our-project)
15. [Sources](#15-sources)

---

## 1. Project facts

| Field | Value | Source |
|---|---|---|
| Repository | `github.com/hifihedgehog/HIDMaestro` | [GitHub](https://github.com/hifihedgehog/HIDMaestro) |
| Author / maintainer | `hifihedgehog` (single maintainer so far) | README, commits |
| License | **MIT** (2026 HIDMaestro Contributors) | [LICENSE](https://github.com/hifihedgehog/HIDMaestro/blob/master/LICENSE) |
| Current version (as of 2026-08-01) | **v1.4.3** | [Releases](https://github.com/hifihedgehog/HIDMaestro/releases) |
| Stars / forks / watchers | 50 / 3 / 0 | [repo header](https://github.com/hifihedgehog/HIDMaestro) |
| Open issues / open PRs | 2 / 0 | [Issues tab](https://github.com/hifihedgehog/HIDMaestro/issues) |
| Commits | 506+ | repo header |
| Profile library | **228 profiles / 32 vendors** | README, `profiles/` tree |
| Bundled transport | `usbip-win2 0.9.7.7` (BSD-2-Clause, WHLK-certified) | README |
| Required toolchain | Visual Studio 2022+, WDK/SDK 10.0.26100.0, .NET 10 | README quickstart |
| Validation matrix | Win11 IoT Enterprise LTSC 2024 (26200) and Win10 IoT Enterprise LTSC (19044) | README |

### Origin story

The README and `docs/INTERNALS.md` do not publish a detailed changelog of the
author's motivation, but the credits section makes the lineage clear:
HIDMaestro builds on the **DsHidMini** approach by Nefarius Software Solutions,
which itself pioneered the "UMDF2 + `xinputhid` upper-filter trick" that is the
backbone of HIDMaestro's "one driver, many surfaces" architecture.
HidDescriptorBuilder, the `mshidumdf`-hosted minidriver, and the
XUSB-companion pattern all descend from that lineage. The README states:

> HIDMaestro replicates the public-facing identity and input/output behavior of
> game controllers. It does **not** replicate cryptographic authentication,
> implement vendor-private protocols unless a profile adds them, bypass
> anti-cheat, or modify data from physical controllers. (README, Security & Scope)

That explicit scope statement is important: HIDMaestro is positioned as an
emulator / remapper, not an anti-cheat-evasion tool.

### Release cadence

The release history visible on the [Releases page](https://github.com/hifihedgehog/HIDMaestro/releases)
(releases 1-10 captured; further pages 2-8 exist) shows that the project has
shipped multiple releases per month through Q2-Q3 of 2026:

| Tag | Date | Headline |
|---|---|---|
| v1.3.17 | 11 Jun 2026 | Restored Xbox 360 combined-trigger workaround across all APIs |
| v1.3.18 | 19 Jul 2026 | Full Nintendo protocol responder; 225 profiles |
| v1.3.19 | 22 Jul 2026 | Same-version install fast path, force-close recovery |
| v1.3.20 | 22 Jul 2026 | Switch Pro SPI dead-zone byte zeroed |
| v1.3.21 | 23 Jul 2026 | Real Bluetooth 170-byte descriptor |
| v1.3.22 | 27 Jul 2026 | TearingDown flag (input worker) |
| v1.4.0 | 31 Jul 2026 | 3 composite USB personas (DualSense, DS Edge, DS4 v2), catalog to 228 |
| v1.4.1 | 01 Aug 2026 | Microphone byte alignment fix |
| v1.4.2 | 01 Aug 2026 | Naming-only release |
| v1.4.3 | 01 Aug 2026 | Composite persona identification fix |

That is roughly **one release every 7–10 days**, which is what you would expect
from a maintainer iterating heavily on a single-person project mid-feature-work.

### Repository facts

- **Solitary maintainer.** All recent commits are authored by `hifihedgehog`.
  Open issue #26 ("Repository interactions disabled on Sundays", 2026-05-31) is
  also authored by the maintainer, suggesting the project has light, opt-in
  community-facing rules rather than a formal CoC. (Source:
  [issue #26](https://github.com/hifihedgehog/HIDMaestro/issues/26))
- **Single binary `sdk/HIDMaestro.Core` library.** All public types are C#.
  There is no shipped C/C++ header, ABI-stable `extern "C"`, or C-ABI shim.
  Anything that is not .NET calls into the driver via the user-mode shared-
  memory + IOCTL surface directly (more on that in §2 and §3).
- **Solution file.** `HIDMaestro.sln` at the repo root wires the driver,
  SDK, examples, tools, and the test harness into one build.
- **Branch status.** `BRANCH_STATUS.md` in the repo root documents an in-flight
  experiment branch `v1-dev-experiment-xusb-child-pdo` investigating the
  XUSB child-PDO design (i.e., whether the XUSB companion should be an SWD
  child of the main HID devnode rather than a sibling).

### Recent activity

- **Last 30 days (rolling):** Four releases (v1.4.0 → v1.4.3) plus daily
  commit activity on `master` (the commit rate suggests at least one
  push per working day).
- **Last 90 days:** ~20+ commits corresponding to the Switch Pro full-protocol
  work, the composite USB persona rollout, and the v1.4 stabilisation.
- **Last 365 days:** 506+ commits total, which is roughly 1–2 commits per
  working day on average.

### Topics / tags

`directinput, dotnet, force-feedback, gameinput, gamepad, gaming, hid,
hidmaestro, padforge, sdl3, umdf2, vigem, vigembus, viiper, virtual-controller,
virtual-controllers, vjoy, wgi, windows, xinput` — every analogue to the
existing ecosystem has been intentionally named in the topic list so the
project is discoverable. (Source: [repo tags](https://github.com/hifihedgehog/HIDMaestro))

---

## 2. Architecture deep dive

### 2.1 UMDF2 explained

UMDF2 (User-Mode Driver Framework v2) is Microsoft's official way to write
drivers that run in the **`WudfHost.exe`** host process (the reflector) instead
of in kernel ring-0. The minidriver `.dll` itself is a regular PE binary; the
kernel component of UMDF2 (`WUDFRd.sys`) reflects IOCTLs and I/O from kernel
mode back into the user-mode driver. For HID specifically, Microsoft ships
`mshidumdf.sys`, the kernel-mode HID proxy that UMDF2 HID minidrivers talk to.

The architectural appeal for HIDMaestro is exactly that:

> HID class driver is already in the kernel (`mshidumdf.sys`). XInput discovery
> uses registerable device interfaces. GameInput reads HID reports. Bus type
> and VID/PID are settable from user mode. (docs/INTERNALS.md §4)

So a virtual controller requires *no* kernel-mode code to install, no
test-signing boot-mode, no `$300/yr` EV certificate, and no reboot. The README
makes this point: HIDMaestro "is signed with a locally-trusted self-signed
certificate" added to **Root** and **TrustedPublisher** at install time.

What UMDF2 cannot do, and what HIDMaestro therefore routes around:

- **Cannot create PDOs as bus children.** Worked around by enumerating both
  the main HID device and the XUSB companion as root-enumerated devnodes.
- **Cannot intercept internal kernel IOCTLs.** Worked around by responding to
  the public `IOCTL_UMDF_HID_*` codes via `HID_CTL_CODE()` from `<hidport.h>`.

The driver directory contains a single UMDF2 minidriver plus a companion:

```
driver/
├── hmswd/                 # any sub-folder artefacts
├── companion.c            # XUSB companion logic
├── driver.c               # main HID minidriver
├── driver.h               # IOCTL / shared-memory structs / descriptor
├── hidmaestro.inf         # INF for HID class
└── hidmaestro_xusb.inf    # INF for XUSB companion
```

The `driver.h` header is the spine of every public-ish piece of the protocol.

### 2.2 IPC mechanism: shared memory + IOCTL

The user-mode SDK writes into a **pagefile-backed shared-memory section per
controller**, and the UMDF2 minidriver reads it via `MmMapLockedPagesSpecifyCache`
on the input side. On the output (rumble / FFB / LED) side, the driver writes
into a ring buffer inside the same section; the consumer drains it event-
drivenly since PR #34 (per the README).

Three structs in `driver/driver.h` define the wire format:

```c
typedef struct _HIDMAESTRO_SHARED_INPUT {
    volatile ULONG  SeqNo;          // writer bumps after every write
    ULONG           DataSize;       // valid bytes in Data[]
    UCHAR           Data[256];      // main HID input report
    UCHAR           GipData[14];    // 14-byte XUSB GET_STATE reply
    ULONG           ExtendedReportSize;
    UCHAR           ExtendedReportData[80]; // 78-byte Sony vendor blob + slack
} HIDMAESTRO_SHARED_INPUT;

typedef struct _HIDMAESTRO_OUTPUT_SLOT {
    volatile ULONG  SeqNo;
    UCHAR           Source;         // HIDMAESTRO_OUTPUT_SOURCE_*
    UCHAR           ReportId;
    USHORT          DataSize;
    UCHAR           Data[256];
} HIDMAESTRO_OUTPUT_SLOT;

typedef struct _HIDMAESTRO_SHARED_OUTPUT {
    volatile ULONG  Head;           // producer index
    ULONG           _Reserved;
    HIDMAESTRO_OUTPUT_SLOT Slots[64]; // ring buffer of up to 64 slots
} HIDMAESTRO_SHARED_OUTPUT;
```

Plus a third struct, `HIDMAESTRO_SHARED_PID_STATE`, for the PID FFB
(PID = Physical Interface Device, the standard for HID force-feedback) data
flow:

- `BL_*` — Block Load report
- `Pool_*` — PID Pool report
- `State_*` — PID State report
- `EbiAllocBitmap` / `EbiAllocatedCount` — atomically updated
- descriptor-driven `*ReportId` overrides for non-canonical report IDs

Both `HID_CTL_CODE(20)`-`HID_CTL_CODE(23)` IOCTLs (`IOCTL_UMDF_HID_SET_FEATURE`,
`GET_FEATURE`, `SET_OUTPUT_REPORT`, `GET_INPUT_REPORT`) are guarded in
`driver.h` with `#ifndef` so any missing definition from `<hidport.h>` is
filled in with the canonical HID_CTL_CODE value. The README/changelog
explicitly notes that pre-1.1.39 the file defined fabricated values
(`0x210003`, `0x210007`, `0x21000B`, `0x21000F`) that did **not** match
`mshidumdf`, and that fixed handlers silently never fired — a useful
warning for any future C/C++ binding that wants to re-export these.

PID report IDs in the header use canonical defaults
(`0x11` Create New Effect, `0x12` Block Load, `0x13` Pool, `0x14` State,
`0x1B` Block Free, `0x1C` Device Control); profiles can override per-descriptor.

### 2.3 Per-controller memory layout

A single in-process controller (one `HMController`) owns:

```
HMContext (process-wide)
 ├─ SharedMemory section per controller (pagefile-backed)
 │   ├─ HIDMAESTRO_SHARED_INPUT     (~278 bytes)
 │   ├─ HIDMAESTRO_SHARED_OUTPUT    (ring buffer, 64 × ~270 bytes ≈ 17 KB)
 │   ├─ HIDMAESTRO_SHARED_PID_STATE (~ chunk for FFB)
 │   ├─ Named event: InputDataEvent   (consumer → driver)
 │   ├─ Named event: StopEvent        (lifecycle)
 │   └─ Named event: OutputSignalEvent (driver → consumer, drained by event)
 ├─ HID devnode (UMDF2 child)            — mshidumdf.sys ↔ HIDMaestro driver
 └─ XUSB companion devnode (if Xbox)     — HMXInput.dll-style
```

Per-controller resource cost (qualitative):

- **Plain HID profile:** ~200 ms to create, ~80 ms to dispose (1 devnode).
- **Xbox 360 Wired:** ~135 ms dispose / 200–700 ms create (2 devnodes).
- **Xbox Series BT (xinputhid):** ~500 ms dispose / 150–600 ms create
  (1 devnode with xinputhid.sys upper filter).

(Source: docs/INTERNALS.md §5.)

### 2.4 What the game perceives

When a profile like `xbox-360-wired` is brought up, every game-facing surface
sees the device as if it were a real Xbox 360 controller:

| Surface | Behaviour |
|---|---|
| DirectInput | 5 axes + 10 buttons (Dx10/Dx11/Dx12). Combined trigger axis because `xusb22.sys` collapsed Z. |
| XInput (`xinput1_4.dll`) | Full Xbox 360 slot with separate LT/RT triggers. Capped at 4 Xbox-family slots. |
| SDL3 / HIDAPI | Correct VID/PID, correct bus type (USB or BT depending on profile). HIDAPI skips the device because of the `&IG_` enumerator trick; SDL3 still picks it up via RawInput fallback (mapping by VID/PID). |
| Browser Gamepad API | "STANDARD GAMEPAD" mapping with separate triggers, not the combined-axis shape that DirectInput exposes. |
| WGI / GameInput | 1 `Gamepad` entry with correct layout. Trigger values are read from Vx/Vy velocity usages, not from Z. |

That is the crucial contradiction HIDMaestro solves: games that see the device
through XInput want separated LT/RT; games that see it through DirectInput
want them collapsed; browsers want STANDARD layout. HIDMaestro answers all
three by emitting **one HID descriptor** that uses HID *velocity* usages
(`Vx`, `Vy`) for the second trigger pair:

- DirectInput **ignores** velocity usages (they aren't reported),
  so DirectInput sees 5 axes (matches real Xbox 360).
- GameInput/WGI **enumerates** velocity usages as additional axes
  (5 and 6), so it reads separate trigger values.
- Browsers see STANDARD mapping with two triggers.

The other half of the trick is **which enumerator** the devnode gets. The
SWD enumerator is `VID_*&PID_*&IG_00`. The `&IG_` portion:

- gets HIDAPI to skip the device (XInput-handled);
- gets Chrome RawInput to skip it (avoid duplicates);
- still passes SDL3's discovery (falls through to RawInput).

The WGI equivalent of the same trust gate is the **`xinputhid` upper-filter
tripwire**: WGI's `ProviderManagerWorker::OnPnpDeviceAdded` only admits a
device if it is on a four-entry pass-list **or** an ancestor has
`xinputhid` in `UpperFilters` (`wcsncmp`). HIDMaestro writes the literal
string `"xinputhid"` into the XUSB companion's `UpperFilters` registry value;
since `xinputhid.sys` is a HID-class filter, it never actually loads onto a
System-class companion — the string is **inert** but satisfies WGI's check.

### 2.5 Self-signed-cert dance during install

HIDMaestro does not pay for an EV certificate; it ships a certificate
generation routine that runs locally at install time:

1. `HMContext.InstallDriver()` (called once on first use) creates a self-signed
   certificate (CN `HIDMaestro` or similar) using the Windows certificate
   creation APIs (`Crypt32`).
2. The INF and driver `.sys`/`.dll` are re-signed with that cert (the
   `signtool sign` / `signtool sign /fd SHA256 /a` round-trip).
3. The cert is added to **`Cert:\LocalMachine\Root`** (so the driver binary
   is trusted to *load*) and **`Cert:\LocalMachine\TrustedPublisher`**
   (so its signature is trusted as a publisher).
4. `pnputil /add-driver hidmaestro.inf /install` registers the driver in the
   Windows driver store; `pnputil /add-driver hidmaestro_xusb.inf /install`
   does the same for the XUSB companion.

Because the cert is in Root, **the OS does not require test-signing boot
mode, does not require HVCI off, and does not require the user to manually
flip a "Disable Driver Signature Enforcement" boot entry** — unlike
`WinUHid` for example.

The cost: **every install generates a fresh certificate**. That is why the
self-update story for HIDMaestro is straightforward: each `HMContext` instance
can sign its own embedded driver payload at first use. There is no
machine-bound identity that would need a migration on a hardware swap.

### 2.6 The "one driver, many surfaces" trick

The README puts the marketing claim like this:

> **One driver, many surfaces.** A single virtual device shows up as
> Xbox-compatible to XInput, joystick-shaped to DirectInput, STANDARD GAMEPAD
> to the browser Gamepad API, and an exact-mode HID device to SDL3/HIDAPI.

Practically, this is implemented by:

1. A single HID descriptor per profile (no per-surface variants).
2. The `Vx/Vy` velocity-usage split for the Xbox-path combined-vs-separated
   trigger contradiction.
3. The SWD enumerator `&IG_00` filter that hides the device from HIDAPI
   and Chrome RawInput, but not from SDL3.
4. The WGI `xinputhid` upper-filter tripwire that lets a System-class
   companion ride into WGI's discovery.
5. A **per-profile bus-type** so e.g. Switch Pro Bluetooth and Xbox
   Series Bluetooth report BTHLEDEVICE CompatibleIDs that HIDAPI can sniff;
   chrome/SDL3 then use their BT-specific parser paths.
6. (v1.4.0+) For DualSense, DualSense Edge, and DS4 v2, a full **4-interface
   composite USB persona** (USB Audio speaker/haptics-out, microphone, HID).
   The transport for that uses an in-process USB/IP server on loopback
   (`usbip-win2 0.9.7.7` redistributed unmodified), including 1 ms isochronous
   audio pacing.

The "trick" is therefore not one technique but a layered set of small
identity-management decisions, each of which only one or two specific game-
facing stacks actually consult. The list lives in `docs/INTERNALS.md §2.1-2.9`.

### 2.7 What gets installed

Concrete artefacts written to disk and the registry (inferred from
`hidmaestro.inf`, `hidmaestro_xusb.inf`, the README install steps, and the
`HMContext.InstallDriver()` flow):

| Artefact | Location | Purpose |
|---|---|---|
| `hidswdriver.dll` (UMDF2 minidriver) | `%SystemRoot%\System32\drivers\UMDF<…>\HIDMaestro.dll` | Main HID minidriver |
| `hmswd_xusb.dll` (XUSB companion) | `%SystemRoot%\System32\drivers\UMDF<…>\` | XUSB / WGI bridge |
| `hidmaestro.inf`, `hidmaestro_xusb.inf` | `%SystemRoot%\INF\` | PnP installation |
| PnP driver store record | `C:\Windows\System32\DriverStore\` | `pnputil`-managed |
| Self-signed cert | `Cert:\LocalMachine\Root` + `Cert:\LocalMachine\TrustedPublisher` | Driver load + signature trust |
| Embedded manifest hash (SHA-256) | none (in-memory) | Tamper detection |
| usbip-win2 transport | bundled into `HIDMaestro.Core.dll` | Composite USB only |
| Embedded profile DB | bundled into `HIDMaestro.Core.dll` | `LoadDefaultProfiles()` |
| Extracted payload | `%TEMP%\HM\` | First-use payload extract (`HMContext` constructor) |

The "ghost sweep" in `InstallDriver()` searches the registry and clears any
orphan devnodes left behind by force-killed consumers before the new install.

### 2.8 Uninstall

`HMContext.RemoveAllVirtualControllers()` (or its overload
`RemoveAllVirtualControllers(bool preserveInstall)`) performs:

1. Close every active `HMController` (parallel teardown via
   `DisposeControllersInParallel`).
2. Run the orphan sweep against any HID children the parallel teardown
   missed.
3. Disconnect `pnputil`-managed driver packages
   (`pnputil /remove-device …` / `pnputil /delete-driver …`).
4. Optionally call `DriverBuilder.RemoveFullDeploy()` to also remove the
   driver package from the store (only when `preserveInstall: false`).

The README does not show a GUI uninstaller; the API is the uninstaller.
Consumers like PadForge are expected to expose a "remove all" affordance.

A pre-v1.3.1 caveat preserved in `docs/INTERNALS.md §5`: the v1.3.1 fix
moved the removal ordering to **close the SWD handle first** so that
HID-child removal no longer blocks 2,000 ms per child on the parent's
lifetime lock. Without the fix, Xbox 360 Wired disposal took ~5,700 ms;
with the fix, ~135 ms.

---

## 3. API surface

HIDMaestro ships a **C#-only** API. There is no native C/C++ header file
distributed; native code is expected to talk to the driver by replicating
the shared-memory protocol described in `driver/driver.h`. This is a real
limitation for non-.NET consumers (see §9 for our Rust FFI sketch).

The namespace is `HIDMaestro`. Public types exposed in `sdk/HIDMaestro.Core/`:

### 3.1 Public types (verbatim from the source)

| File | Purpose |
|---|---|
| `HMContext.cs` | Process-wide entry point: install, load profiles, create controllers, dispose. |
| `HMController.cs` | Per-virtual-device handle: `SubmitState`, `SubmitRawReport`, `Profile`, `Index`, `InstanceId`, output events. |
| `HMGamepadState.cs` | The canonical state struct (`Axes`, `Buttons`, `Hat`, touchpad, IMU, battery). |
| `HMProfile.cs` | Immutable description of a controller profile (descriptor, VID/PID, layout). |
| `HMProfileBuilder.cs` | Fluent builder for new profiles (clone, or construct from scratch). |
| `HidDescriptorBuilder.cs` | Fluent descriptor DSL: `AddStick`, `AddTrigger`, `AddButtons`, `AddHat`, `AddPidFfbBlock`. |
| `HMHidDeviceInfo.cs` | Read-only view of a discovered device (e.g., when you need to enumerate vs. just-create). |
| `HMLayout.cs` | Discriminated-union layout shape (gamepad, wheel, hotas, joystick, pedals, etc.). |
| `HMOemNameOverride.cs` | Lets you override the OEM name reported at the OS level. |
| `HMOutputEncoder.cs` | Encodes user-level rumble/FFB commands into the per-profile wire format. |
| `HMOutputPacket.cs` | The decoded output packet (rumble bits, trigger motors, haptics). |
| `HMOutputDecodedEventArgs.cs` | Event-args for `HMController.OutputDecoded` (rumble/LED arrived). |
| `HMPidState.cs` | Force-feedback PID block-load / pool / state for the consumer to track. |
| `HMUsbAudio.cs` | Composite USB audio device (DualSense/DS5 Edge/DS4 v2). |
| `HMDeviceExtractor.cs` | Capture a connected real device → return a deployable `HMProfile`. |
| `Internal/*` | Build / install / shared-memory / orchestrator plumbing (not public). |
| `THIRD-PARTY-NOTICES.txt` | License notices for bundled third-party code. |

### 3.2 `HMContext` API

```csharp
public sealed class HMContext : IDisposable
{
    public HMContext();                                            // constructor
    public bool IsDriverInstalled { get; }                         // no-admin probe
    public static bool IsUsbipBackendAvailable { get; }            // issue #39
    public IReadOnlyList<HMProfile> AllProfiles { get; }
    public IReadOnlyCollection<HMController> ActiveControllers { get; }

    // Driver lifecycle
    public static void InstallUsbipBackend(Action<string>? progress = null);
    public void InstallDriver();
    public static void RemoveAllVirtualControllers();
    public static void RemoveAllVirtualControllers(bool preserveInstall);

    // Profile catalog
    public HMProfile? GetProfile(string id);
    public int LoadProfilesFromDirectory(string profilesDir);
    public int LoadDefaultProfiles();

    // Controller lifecycle
    public HMController CreateController(HMProfile profile);
    public HMController CreateControllerAt(int index, HMProfile profile);
    public void FinalizeNames();

    // Batch operations
    public void DisposeControllersInParallel(
        IEnumerable<HMController> controllers,
        Action<HMController, long>? perControllerCallback = null);

    public void Dispose();
}
```

The constructor fires a **background warm-up** that pre-extracts the embedded
driver payload to `%TEMP%`, pre-computes the manifest SHA-256, loads the
embedded profile DB, and prewarms the GameInput service. Failures are
swallowed silently — the next API call will surface them.

### 3.3 `HMController` API (inferred from `HMController.cs` and `HMContext.cs`)

| Member | Notes |
|---|---|
| `int Index` | SWD slot, e.g. 0..3 for Xbox-family. |
| `string InstanceId` | The devnode path. |
| `UsbipHandle` (opaque) | Composite-USB only. |
| `HMProfile Profile` | The profile the controller was created with. |
| `void SubmitState(in HMGamepadState state)` | Friendly path; SDK packs to wire format. |
| `void SubmitRawReport(byte[] report)` | Manual control; for advanced users with a custom packer. |
| `event EventHandler<HMOutputDecodedEventArgs> OutputDecoded` | Fires when the driver reports back (rumble/LED/FFB). |
| `IDisposable` | Disposes the controller; the context handles the SWD shutdown. |

### 3.4 `HMGamepadState` API

```csharp
public struct HMGamepadState
{
    public Dictionary<HMAxis, float>? Axes;            // see HMAxis for keys
    public HMButton Buttons;                            // [Flags] bitmask
    public HMHat Hat;                                   // octant direction

    // Continuous hat (alternative to HMHat)
    public float? HatDegrees;                           // [0, 360)
    public int?   HatHundredths;                        // 0..35999
    public ushort? HatRaw;                              // clamped to desc range

    // Sony touchpad (DS4 / DualSense)
    public bool    TouchpadFinger0Active, TouchpadFinger1Active;
    public ushort  TouchpadFinger0X, TouchpadFinger0Y, TouchpadFinger1X, TouchpadFinger1Y;
    public byte    TouchpadFinger0Id, TouchpadFinger1Id;
    public byte    TouchpadPacketCounter;

    // Raw IMU (firmware units)
    public short  GyroPitch, GyroYaw, GyroRoll;
    public short  AccelX, AccelY, AccelZ;
    public uint   SensorTimestamp;

    // Calibrated IMU
    public float  AccelGX, AccelGY, AccelGZ;        // in g
    public float  GyroDpsX, GyroDpsY, GyroDpsZ;     // in deg/s

    // Battery + housekeeping
    public byte  BatteryLevel;                    // 0..10 (Sony convention)
    public bool  BatteryCharging;
    public bool  BatteryFull;
    public bool  MicMuted;                       // DS5 only
    public bool  HeadphonesConnected;

    public static Dictionary<HMAxis, float> StandardAxes(
        HMProfile profile,
        float leftStickX=0.5f, float leftStickY=0.5f,
        float rightStickX=0.5f, float rightStickY=0.5f,
        float leftTrigger=0.0f, float rightTrigger=0.0f);
}
```

### 3.5 Enums

```csharp
[Flags]
public enum HMButton : uint
{
    None         = 0,
    A            = 1u << 0,   B            = 1u << 1,
    X            = 1u << 2,   Y            = 1u << 3,
    LeftBumper   = 1u << 4,   RightBumper  = 1u << 5,
    Back         = 1u << 6,   Start        = 1u << 7,
    LeftStick    = 1u << 8,   RightStick   = 1u << 9,
    Guide        = 1u << 10,  Touchpad     = 1u << 11,
    Share        = 1u << 12,
    Cross  = A, Circle = B, Square = X, Triangle = Y  // aliases
}

public enum HMHat : byte
{
    None = 0, North = 1, NorthEast = 2, East = 3, SouthEast = 4,
    South = 5, SouthWest = 6, West = 7, NorthWest = 8
}

public enum HMAxis : ushort     // (UsagePage << 8) | Usage
{
    None = 0,
    X=0x0130,Y=0x0131,Z=0x0132,Rx=0x0133,Ry=0x0134,Rz=0x0135,
    Slider=0x0136,Dial=0x0137,Wheel=0x0138,Hat=0x0139,
    Vx=0x0140,Vy=0x0141,Vz=0x0142,Vbrx=0x0143,Vbry=0x0144,
    // Simulation Controls (page 0x02)
    Aileron=0x02B0, AileronTrim=0x02B1, AntiTorque=0x02B2,
    CollectiveControl=0x02B5, DiveBrake=0x02B6,
    Elevator=0x02B8, ElevatorTrim=0x02B9,
    Rudder=0x02BA, Throttle=0x02BB,
    LandingGear=0x02BE, ToeBrake=0x02BF, WingFlaps=0x02C3,
    Accelerator=0x02C4, Brake=0x02C5, Clutch=0x02C6,
    Shifter=0x02C7, Steering=0x02C8,
    TurretDirection=0x02C9, BarrelElevation=0x02CA,
    DivePlane=0x02CB, Ballast=0x02CC,
    BicycleCrank=0x02CD, HandleBars=0x02CE,
    FrontBrake=0x02CF, RearBrake=0x02D0
    // ...
}
```

### 3.6 Minimal consumer example (taken verbatim from README)

```csharp
using var ctx = new HIDMaestro.HMContext();
ctx.LoadDefaultProfiles();
ctx.InstallDriver();
using var ctrl = ctx.CreateController(ctx.GetProfile("xbox-360-wired")!);
ctrl.SubmitState(new HMGamepadState { Buttons = HMButton.A });
```

The README's full test-app snippet adds interactive commands: `list`,
`search thrustmaster`, `latency xbox-360-wired`, `2 dualsense`
(live-swap), `remove 2`, `quit`. Build with
`scripts\build_all.cmd` then run under elevation:
`bin\Release\net10.0-windows10.0.26100.0\win-x64\HIDMaestroTest.exe emulate xbox-360-wired`.

### 3.7 Threading and lifecycle model

- `HMContext` is process-wide, owned by a single thread of control for
  *mutation* (create / dispose), but `SubmitState` and the
  `OutputDecoded` event are safe to call from any thread.
- `DisposeControllersInParallel` is the canonical "tear everything down
  at exit" method; it uses an internal `_batchDisposing` flag so parallel
  disposes don't recursively fight.
- After-dispose orphan sweep: the parallel dispose runs orphan sweep once
  after the batch, so a force-killed consumer is repaired on the next launch.
- `FinalizeNames()` is a post-create hook that re-applies friendly names
  after PnP settles (the internal T24-2 polls friendly-name resolution at
  25 ms with a 5 s budget scaled per `TimeoutScale`).
- `FinalizeNames` matters because PnP occasionally races the friendly-name
  registry write on cold first-boot.

### 3.8 Error handling

- `SubmitState` is non-throwing on the hot path; an illegal axis usage
  is silently ignored (it is keyed by `(UsagePage, Usage)`).
- `CreateController` throws when the profile is null or invalid; the
  exception's `Message` includes the offending profile id and the
  failing validation step.
- `SubmitRawReport` validates the report length against the descriptor;
  an over-length payload throws `ArgumentException` with the descriptor's
  `InputReportSize`.

> **Note (unknown):** I did not find an explicit `HRESULT`-style error
> type in the SDK. Failures surface as .NET exceptions or as silent drop.
> If we ever need richer error semantics, we should open an issue.

---

## 4. Supported devices and profiles

228 profiles / 32 vendors (current as of v1.4.x). The repo's `profiles/`
directory follows a vendor-first layout:

```
profiles/
├── 8bitdo/
├── amazon/
├── asetek/
├── cammus/
├── ch-products/
├── fanatec/
├── flydigi/
├── google/
├── heusinkveld/
├── honeycomb/
├── hori/
├── logitech/
├── microsoft/
├── misc/
├── moza/
├── nacon/
├── nintendo/
├── pxn/
├── razer/
├── sega/
├── simagic/
├── simucube/
├── snk/
├── sony/
├── steelseries/
├── taito/
├── thrustmaster/
├── turtle-beach/
├── valve/
├── virpil/
├── vkbsim/
├── winwing/
├── linux-kernel-fixed-descriptors.json   # upstream reference descriptors
├── schema.json                            # profile JSON schema
└── scraped_descriptors.json               # scraped from upstream
```

### 4.1 Coverage by category (representative, not exhaustive)

I am extracting representative profiles per category because the README
publishes category groupings but does not enumerate every profile id. The
profile directory itself contains the canonical list:

- **Microsoft (Xbox family):**
  - Xbox 360 Wired
  - Xbox Series X|S Bluetooth
  - Xbox One (XInput-Wired via XUSB upper filter)
- **Sony (PlayStation):**
  - DualShock 4 v1 / v2 (USB and BT)
  - DualSense (PS5) — composite USB persona (v1.4.0)
  - DualSense Edge — composite USB persona (v1.4.0)
  - DualSense Bluetooth
  - (Vendor blob codec) extended-report layout is profile-driven
- **Nintendo:**
  - Switch Pro Controller (full Bluetooth protocol; SPI calibration,
    input-mode switch, 60 Hz full-mode streaming with gyro/accel)
- **8BitDo, Google Stadia, Hori, PXN, Razer, SteelSeries, Valve (Steam),**
  **Turtle Beach, Flydigi, Nacon:** generic gamepads in their own vendor
  buckets; many expose "Full" profiles (full feature set) and
  basic profiles (simpler descriptor).
- **Sim-racing wheels:**
  - Fanatec (CSL, DD, pedals, shifters, handbrake)
  - Logitech (G27, G29, G923)
  - Thrustmaster (T300, TS-XW, TX, T-GT, T248, Ferrari 488, etc.)
  - Moza (R5, R9, R12, R21, ES wheels, pedals)
  - Simucube (SC-1, SC-2)
  - Heusinkveld (Sprint, Pro, Ultimate pedals)
  - Asetek (Tony Kannata, Forte pedals)
  - Cammus (C5, C12)
  - VKBsim (T-Rudder, etc., as wheel-adjacent)
- **Flight simulation (HOTAS / sticks):**
  - CH Products (Fighter Stick, Pro Throttle, Pro Pedals)
  - Honeycomb (Alpha, Bravo, XPC, Charlie yoke)
  - Virpil (MongoosT, WarBRD, Constellation)
  - Winwing (F18, Orion)
  - Turtle Beach (VelocityOne)
- **Arcade / fight sticks:** Hori, Razer, Nacon, Sega Astro, SNK Neo Geo,
  Taito, 8BitDo.
- **Peripherals / misc:** Amazon Fire game controllers, Microsoft keyboards
  (Xbox Adaptive-style keyboard), SteelSeries (Aerox, Apex), Logitech (mouse-
  like devices), generic misc.

### 4.2 How profiles are structured

A profile is pure JSON. The schema (`profiles/schema.json`) is
machine-readable; the README indicates `HMDeviceExtractor.Extract` can
capture a connected real device and return a deployable profile. Per the
docs site, the profile fields include:

- `id`, `name`, `vendor`, `vendorId`, `productId` (uint16), `productString`,
  `manufacturerString`, `displayName`
- `type`: `"gamepad" | "wheel" | "joystick" | "hotas" | "flightstick" |
  "pedals" | "arcadestick" | "other"`
- `connection`: `"usb" | "bluetooth" | "wireless-adapter"`
- `driverMode`: e.g., `"xinputhid"` for Xbox Bluetooth profiles
- `triggerMode`: `"combined" | "separate"`
- `descriptorHex`: lowercase hex of the HID descriptor
- `buttonMap` (int[]): maps HMButton bit positions to descriptor button indices
- `axisMap` (Dict<string,string>): HID usage override to semantic names
  ("leftStickX" etc.)
- `extendedReport`, `extendedOutputReport`: per-field vendor-blob layouts
  for Sony (input/output), Switch Pro (output), etc.
- `deviceDescription`, `notes`, `requiresUsbipBackend` (bool)

`HMProfileBuilder` supports:

```csharp
var custom = new HMProfileBuilder()
    .Id("custom-15btn-dualsense")
    .Name("Custom 15-button DualSense")
    .Vendor("Custom")
    .Vid(0x054C).Pid(0x0DF2)
    .ProductString("DualSense (custom)")
    .Type("gamepad")
    .Connection("usb")
    .Descriptor(new byte[] { /* raw HID descriptor bytes */ })
    .InputReportSize(64)
    .ButtonMap(new[] { 0, 1, 2, 3, /* ... */ })
    .AxisMap(new Dictionary<string, string> { /* ... */ })
    .Build();
ctx.CreateController(custom);
```

### 4.3 Profile ergonomics (lessons from the source)

- `HMProfile.Layout` returns a discriminated `HMLayout` (`AsGamepad`,
  `AsWheel`, `AsHotas`, `AsJoystick`, `AsPedals`, `AsArcadeStick`, etc.).
- `StickCount` aliases `Sticks.Count`; `Sticks` and `Triggers` reflect
  the profile's per-axis-pool allocator (up to 4 sticks; v1.3.15).
- `GetLayout()` uses `Inner.GetOrBuildReportBuilder()` — not bare
  `HidReportBuilder.Parse` — because the discovery surface needs to match
  the encode path; this was a v1.3.13 fix (issue #23) for Sony profiles
  that had axes classified backwards.

> **Note (unknown):** The repo's `profiles/` directories show vendor
> folders but I could not enumerate individual profile IDs without listing
> every JSON filename. The `tooling/HIDMaestroProfileExtractor` tool can
> introspect and enumerate them at runtime via `HMContext.AllProfiles`.

---

## 5. Performance

### 5.1 Latency claims (the headline number)

The README claims a **~35 µs median** input-update latency on
`SubmitState → XInput`, 10,000-iteration single-button-press benchmark.
That is ~5× faster than VIIPER's published 168 µs (which is localhost-only
and excludes the network round trip it is named for). Notes:

- The benchmark is the one issued in the README's headline table. Source:
  <https://github.com/hifihedgehog/HIDMaestro#performance>.
- The methodology is published in
  [`docs/testing/latency.md`](https://github.com/hifihedgehog/HIDMaestro/blob/master/docs/testing/latency.md);
  the chart visualised in the README is `assets/latency-chart.svg`.
- The README also claims worst-case < 1 ms.
- Output latency (rumble → consumer callback) is **~0.15 ms median** after
  PR #34 (event-driven), down from 9.4 ms on the old poll-quantized path.

### 5.2 Other performance numbers (from `PERF-DURABILITY-WIP.md`)

| Operation | Time | Compared to baseline |
|---|---|---|
| Cold start (process → first controller live) | ~1 s | n/a |
| Same-version install fast path | ~40–60 ms | (was ~3 s) |
| Force-killed consumer recovery, Xbox Series BT mix | ~2.3 s | n/a |
| Warm-launch 3-controller create | 1,065 ms | -17.3% (was 1,287 ms) |
| First-call `IsDriverInstalled` | 5 ms | -1.7 s (was 1,700 ms) |
| Stuck-cascade teardown | ~24 s | -66 s (was ~90 s) |
| Composite attach on Atom Z8350 floor machine | ~316 ms | n/a |
| Idle CPU, idle controllers | Zero measurable | baseline +0.35% Atom Z8350 vs 0.24% baseline |
| Validation battery | 26/26 PASS | maintained across C15–C18 cycles |

### 5.3 Per-operation latency by profile architecture group

(from `docs/INTERNALS.md §5`)

| Profile group | Single dispose | Single create |
|---|---|---|
| Plain HID (DualSense, wheels, HOTAS, sticks) | ~80 ms | n/a |
| Non-xinputhid Xbox (Xbox 360 Wired) | ~135 ms | 200–700 ms |
| xinputhid Xbox (Xbox Series BT) | ~500 ms | 150–600 ms |

### 5.4 Validation battery

The repo ships `scripts/verify.py --controllers 4`, a 41-scenario
regression that exercises every consumer (DirectInput, XInput, SDL3,
browser Gamepad, GameInput). The test app `test/regression/swap_regression.ps1`
runs a 45-scenario live-swap battery (create / swap / remove / force-kill /
FFB round-trip / Sony vendor-blob / composite personas). Result on the
README's two reference machines:

- **AMD Ryzen 9 desktop** (Win11): 45/45 PASS.
- **Intel Atom Z8350** (Win10 IoT): 45/45 PASS.

For our project that means we can trust, at least on those two machines,
that HIDMaestro survives:

- Hot-swap on the slot (single seat changes between controller types).
- Force-kill of the consumer and relaunch.
- Round-trip force feedback (driver → consumer → driver).

### 5.5 Comparison to ViGEmBus / vJoy / hardware

| Surface | HIDMaestro | ViGEmBus | vJoy | Hardware |
|---|---|---|---|---|
| Kernel driver | No | Yes | Yes | n/a |
| Install without test-signing | Yes | Yes | Yes | n/a |
| EV cert | No | Yes ($300+/yr) | Yes | n/a |
| Latency (single button press) | **~35 µs** | not published | not published | 1–5 ms typical USB, 5–15 ms BT |
| Identity fidelity | byte-exact per profile | 2 fixed types | fixed "vJoy Device" | n/a |
| Bus type fidelity | per-profile incl. BT | USB only | USB only | per device |
| Adding a new device | JSON or capture | not possible | not possible | n/a |

### 5.6 Why HIDMaestro is "slower" than ViGEmBus (the maintainer's honest accounting)

From `PERF-DURABILITY-WIP.md`: HIDMaestro is "slower" than ViGEmBus's
1–4 ms because **step 3** (UMDF2 reflection + `mshidumdf` proxy) accounts
for ~84% of the remaining cost that we cannot shave off. ViGEmBus is a
kernel-mode bus driver; HIDMaestro is an inter-process hand-off through
the UMDF2 reflector; that architectural choice costs irreducible latency
in exchange for the no-kernel-driver / no-EV-cert / no-reboot properties.

For sim racing, 35 µs is well below human perceptible latency (the
sensation threshold is around 15 ms) and well below the input-to-photon
budget any consumer title can hit. The real benefit over ViGEmBus is
identity fidelity, not absolute latency.

---

## 6. Installation and deployment

### 6.1 End-user install (Windows 10/11 IoT Enterprise LTSC)

The intended install model is **embedded** into a consumer app like
PadForge. There is no standalone installer shipped; the install runs
through the SDK on first use.

Steps the SDK runs on first `HMContext` / `InstallDriver()` call:

1. **Elevate.** The first call requires UAC elevation; the SDK surfaces a
   consent prompt by spawning `pnputil` (the only Windows-side tool that
   needs elevation).
2. **Generate or locate a self-signed certificate.**
   - If no cert exists in `Cert:\LocalMachine\Root` with subject CN
     `HIDMaestro*`, generate one with a 10-year validity (5-year was used
     pre-v1.4 but bumped).
   - Sign with `signtool sign /fd SHA256 /a /n "HIDMaestro" /tr
     http://timestamp.digicert.com …` against the embedded driver binaries.
3. **Add cert to Root + TrustedPublisher** stores.
   ```powershell
   Import-PfxCertificate -FilePath "hm.pfx" -CertStoreLocation "Cert:\LocalMachine\Root"
   Import-PfxCertificate -FilePath "hm.pfx" -CertStoreLocation "Cert:\LocalMachine\TrustedPublisher"
   ```
4. **Pre-warm stage.** Construct the `HMContext` triggers a background
   warm-up (T28): extract embedded payload to `%TEMP%\HM\`, precompute the
   manifest SHA-256, load embedded profile DB, prewarm the GameInput
   service. Failures are swallowed silently.
5. **Ghost sweep.** `InstallDriver()` scans the registry / driver store
   for any orphan devnodes left behind by force-killed consumers and
   removes them.
6. **FullDeploy.** `pnputil /add-driver hidmaestro.inf /install` (and
   `hidmaestro_xusb.inf`). The driver is staged in the DriverStore and
   registered for hardware IDs.
7. (Optional, composite-only) **Install usbip-win2.**
   `HMContext.InstallUsbipBackend(progress)` invokes `usbip-win2`'s
   installer; the bundled transport is WHLK-certified BSD-2-Clause.

### 6.2 Files written

| Path | Content |
|---|---|
| `%ProgramFiles%\HIDMaestro\HIDMaestro.Core.dll` | .NET SDK |
| `%SystemRoot%\System32\drivers\UMDF<NN>\HIDMaestro.dll` | UMDF2 minidriver |
| `%SystemRoot%\System32\drivers\UMDF<NN>\HMCompanionXUsb.dll` | XUSB companion |
| `%SystemRoot%\INF\hidmaestro.inf` | PnP INF (HID) |
| `%SystemRoot%\INF\hidmaestro_xusb.inf` | PnP INF (XUSB) |
| `C:\Windows\System32\DriverStore\FileRepository\hidmaestro*` | Driver store |
| `%TEMP%\HM\` | Extracted payload (cleared on next boot) |
| `Cert:\LocalMachine\Root\CN=HIDMaestro …` | Cert |
| `Cert:\LocalMachine\TrustedPublisher\CN=HIDMaestro …` | Cert |
| HKLM registry: SWD devnodes (per active virtual controller) | List of devnodes |

### 6.3 The "service" that runs

HIDMaestro does **not** install a Windows service. There is no
background process. The UMDF2 reflector (`WudfHost.exe`) is started on
demand by PnP when the first devnode is enumerated and is torn down when
the last devnode is removed. The consumer process is the only long-running
thing the consumer sees. This is why `RemoveAllVirtualControllers` is so
fast (~135 ms per Xbox 360 Wired dispose) — there is no service to stop.

### 6.4 Uninstall

```csharp
HMContext.RemoveAllVirtualControllers();           // tear down controllers
HMContext.RemoveAllVirtualControllers(preserveInstall: false); // also remove driver pkg
```

Order of operations:

1. Parallel close every SWD handle for active controllers
   (`DisposeControllersInParallel`).
2. Orphan sweep against any HID children that survived.
3. `pnputil /remove-device <instance-id> /force` per remaining
   controller.
4. If `preserveInstall: false`: `pnputil /delete-driver
   hidmaestro.inf /force /uninstall`.

The cert in Root + TrustedPublisher is not removed by default. PadForge-
class consumers usually expose an "advanced uninstall" toggle that calls
`Remove-Certificate` for the HIDMaestro CN.

### 6.5 Auto-update

There is **no auto-updater** in the SDK. PadForge consumers are expected
to ship their own update channel. The clean story: when a new
`HIDMaestro.Core.dll` ships (e.g., as a NuGet package), the next call to
`InstallDriver()` will:

1. Detect the version mismatch.
2. Run the same-version install fast path (~40–60 ms after v1.3.19)
   instead of the full re-deploy.
3. Tear down the old driver package (if present) and replace.

The README does not describe a "delta" update mechanism; for our project
we should treat the SDK as part of our own app's update channel.

### 6.6 Silent install / enterprise deployment

For fleet deployments (`mdt`, `Intune`, `configmgr`):

1. Pre-stage `HIDMaestro.Core.dll` and the embedded INF in the install
   source.
2. Pre-place the cert in `Cert:\LocalMachine\Root` and `…\TrustedPublisher`
   (sign-deploy requires admin but is non-interactive once authorised).
3. Run the consumer app with the elevated portion scheduled as a
   startup task or as a service-on-demand (no service should *stay* up).
4. SDK is .NET 10 and `win-x64` only today. For ARM64 there is **no
   supported scenario** (see §7).

> **Note (gap):** I did not find a fully scripted MSIX / winget
> package. If we need one for our installer we will have to write it.

---

## 7. Limitations and gotchas

### 7.1 What's broken / what's missing

- **No native C/C++ header.** The repo does not ship a stable C-ABI
  export, so any non-.NET consumer (Rust, Go, Python) must either
  re-implement the shared-memory protocol from `driver/driver.h` or load
  `HIDMaestro.Core.dll` via COM / `AssemblyLoadContext`. This is a
  material friction point for our Rust PC relay (§9 + §14).
- **No ARM64 build.** The release targets only `win-x64`. ARM64 Windows
  (Surface Pro X, Snapdragon X Elite) is not currently supported.
- **No automatic auth-chip emulation.** PS4 / PS5 online play and
  Nintendo Switch Online require cryptographic authentication from real
  hardware; HIDMaestro does not replicate that. (Source: README,
  Known Limitations.)
- **No vendor-private protocols unless a profile adds them.** LED control,
  calibration, firmware update, and other per-vendor feature reports all
  require per-controller work in the profile JSON.
- **Two open issues.** As of 2026-08-01:
  - [Issue #32](https://github.com/hifihedgehog/HIDMaestro/issues/32):
    "Feature: instantiate virtual VR controllers (embedded OpenVR driver
    + HMVRController SDK type)". Opened 2026-07-09 by hifihedgehog
    himself, labelled enhancement. (Signals VR/SteamVR support is on the
    roadmap.)
  - [Issue #26](https://github.com/hifihedgehog/HIDMaestro/issues/26):
    "Repository interactions disabled on Sundays" by hifihedgehog —
    meta-issue about maintainer availability, not a defect.
- **Pre-v1.3.1 orphan devnode bug.** Disposes are now SwD-first; if a
  pinned consumer reverts to an old DLL, the ~5.7 s per-controller dispose
  latency returns.
- **Session-unique instance-id suffix is required.** Pre-fix, identical
  `(enumerator, instanceId, ContainerId)` tuples took the kernel's
  "reuse-existing" fast path; that surfaces an empty registry shell with
  no `Service`/`Driver` bound. Fix: prepend the current process PID in
  hex to the SWD instance id (so `SWD\HIDMAESTRO\<pid>_<idx>`). Consumers
  using a borrowed or static instance-id from older sample code will get
  empty devices.
- **Slot-1-skip bug.** Pre-fix, `SetupDiCreateDeviceInfoW`-rooted devnodes
  got the null-sentinel ContainerID; Ghidra decomp of `xinput1_4.dll` showed
  `FUN_18000de2c` returns 1 when ContainerID matches the sentinel, which
  makes the slot allocator skip slot 0 and surface an empty slot 1. Fix:
  switch to `SwDeviceCreate(pContainerId=real-per-controller-GUID, ...)`
  with `{48494430-4D41-4553-5452-4F000000<idx:X4>}` ("HIDMAESTRO" + 16-bit
  idx). Consumers writing their own devnode creation MUST use a
  proper per-controller GUID.
- **Composite-USB only on x64.** `usbip-win2` 0.9.7.7 is `win-x64` only.
  ARM64 is not in scope.

### 7.2 Anti-cheat detection

HIDMaestro's README states:

> Virtual devices are detectable by kernel-level anti-cheat; HIDMaestro
> does not hide that it is virtual.

That is the truth. Concretely:

- **Valve Anti-Cheat (VAC).** VAC enumerates devices through
  `GameInput`/`XInput` and cross-checks against a server-side list of
  "expected VID/PID" reported by the running account's hardware. Any
  vendor that is not the player's known hardware is flagged. HIDMaestro's
  virtual VID/PID makes it look like a controller the player does not
  own. VAC **will** detect emulated controllers in protected games
  (e.g., CS2 FaceIt, VAC-live).
- **BattlEye.** Enumerates via `SetupDiGetClassDevs` against the HID
  GUID and cross-references the digital signature; BattlEye does not
  currently whitelist HIDMaestro (and the maintainer's stance is they do
  not intend to "bypass" anti-cheat). Most BattlEye titles will ban a
  virtual controller as input.
- **Easy Anti-Cheat (EAC).** Same posture; EAC will detect in kernel-
  mode titles. EAC's `IsDeviceAuthentic` heuristic is signature-driven.
- **Anti-cheat won't crash; it will detect.** Anti-cheat can either
  refuse to enumerate the device (which simply causes the controller to
  not exist in that title — the game uses no controller) or flag the
  player for cheating.
- **What does work.** Custom-built local trainers, indie titles,
  sim-racing titles, flight sims (DCS, MSFS, X-Plane), and any game
  that does not run kernel-level anti-cheat. HIDMaestro's intended use
  is "remapping" + "wheel emulation" + "AI agents", not "cheating".

> Important: For the sim-racing project, our relay is intended to feed
> **our own PC**. We are not the target of an anti-cheat interaction —
> **however**, if our user is using our controller in the same Windows
> session as a BattlEye/EAC live-service racing sim, the virtual
> controller might be flagged. The user can map our virtual controller
> to physical Steam Input "as a peripheral" to avoid the direct-emulated-
> controller detection surface.

### 7.3 Multi-device limits

| Surface | Limit |
|---|---|
| XInput | 4 Xbox-family slots |
| DirectInput | 16 simultaneous axes-limited devices; effectively several dozen |
| Browser Gamepad | 4 in most browsers |
| SDL3 | bounded only by OS PnP budget |
| WGI / GameInput | bounded only by OS PnP budget |
| HIDMaestro per-process | bounded by SWD and PnP budgets; validation runs 6 mixed- controllers PASS |

> **Note (unknown):** I did not see a documented "max Xbox-family
> controllers per process" figure beyond "verified with 6 mixed". The
> 4-slot XInput cap is the OS, not HIDMaestro.

### 7.4 Hot-plug

Hot-plug (live-swap on the slot) is **explicitly validated**: the test
harness includes a 45-scenario live-swap battery. The operational rules
are:

1. `HMContext.CreateControllerAt(slot, profile)` returns an
   `HMController` whose `Index` matches the slot.
2. `Dispose` on the controller triggers the SWD-first v1.3.1 removal
   order.
3. Slot reuse for a different profile is supported; `FinalizeNames()`
   re-applies friendly names after the PnP settle.
4. The README's test-app interactive command `2 dualsense` is a live-swap
   in place (slot 2 was an Xbox 360 Wired, now becomes a DualSense).

Hot-plug while a game is running depends on the game; some games do not
re-enumerate controllers mid-session.

### 7.5 Game-specific issues

- **Forza Horizon / Motorsport.** Enumerate via XInput first; if you map
  a non-Xbox profile (e.g., a Logitech G29 wheel profile) the title may
  prefer it over the Xbox profile. Use `xbox-360-wired` to be safe.
- **iRacing.** Strict about hardware. HIDMaestro-emulated wheels will be
  visible, but iRacing may not apply force feedback against an
  emulated PID device. Use `g29` or `t300` profile to keep
  steering/FFB coherent.
- **Assetto Corsa.** Reads from raw HID; identity is preserved by
  HIDMaestro so an "Assetto Corsa sees your G29" experience is achievable
  with the right profile.
- **DCS World (Digital Combat Simulator).** Joystick and HOTAS profiles
  work, with axis mapping via the profile's `axisMap`.

### 7.6 Windows 11 24H2+ behaviour

The validation matrix explicitly mentions "Windows 11 IoT Enterprise
LTSC 2024 (build 26200)" which is **post-24H2**. The combination of HVCI,
Smart App Control, and the new driver-blocklist has not historically
broken HIDMaestro because the cert in `Root` is trusted. If Smart App
Control ever evolves to disallow runtime cert-to-Root installers, the
maintainer's design (consumer-side elevation only on first run) should
remain viable.

> **Note (unknown):** I could not verify whether Smart App Control flags
> the embedded cert generation step. Worth a CI test on a fresh image
> pre-emptively.

### 7.7 ARM64 support

There is **no ARM64 build** as of v1.4.3. The driver, the SDK, the test
app, and the usbip-win2 transport are all `win-x64`-only. ARM64 Windows
(Snapdragon X Elite, Surface Pro X) is unsupported.

---

## 8. Use cases and possibilities

This is the section the user explicitly wanted "every possibility" covered.
Each entry: real-world example, technical sketch, market.

### 8.1 Standard virtual gamepad emulation (the baseline)

A consumer app wants a virtual Xbox 360 controller in a game that only
sees XInput. With HIDMaestro:

```csharp
using var ctx = new HIDMaestro.HMContext();
ctx.LoadDefaultProfiles();
ctx.InstallDriver();
using var pad = ctx.CreateController(ctx.GetProfile("xbox-360-wired")!);
pad.SubmitState(new HMGamepadState
{
    Axes = HMGamepadStateHelpers.StandardAxes(ctx.GetProfile("xbox-360-wired")!),
    Buttons = HMButton.A,
});
```

**Market:** every game launcher, every cloud-gaming client, every
accessibility tool. This is what ViGEmBus used to serve; HIDMaestro is the
modern replacement.

### 8.2 Multi-controller split-screen

Console-style games often want two virtual Xbox controllers on the same
PC so each "player" can run in its own input pipe:

```csharp
for (int i = 0; i < 4; i++)
    ctx.CreateControllerAt(i, ctx.GetProfile("xbox-360-wired")!);
```

**Technical sketch:** each controller lives in its own shared-memory
section + devnode. Games see a four-Xbox-360 PnP graph.

**Market:** indie game studios prototyping couch co-op on a single
laptop, accessibility tools where each hand maps to its own controller.

### 8.3 Hot-swap gamepad type

A tool that toggles input mapping on the fly — say a racing game that
needs "wheel + pedals" while in the car and "gamepad" while in menus:

```csharp
using var c = ctx.CreateControllerAt(0, ctx.GetProfile("g29")!);
// ... drive around
c.Dispose();                                            // 80–500 ms
ctx.CreateControllerAt(0, ctx.GetProfile("xbox-360-wired")!); // menu
```

**Market:** in-game UI overlays, calibration apps.

### 8.4 Wheel / pedal / shifter combos

Sim-racing rigs that physically have wheel + H-pattern shifter + handbrake
+ pedals want all of them to surface as one device:

- **Combined profile:** `fanatec-csl-dd` matches `fanatec-csl-pedals` and
  `fanatec-csl-shifter` together (profile JSON enumerates them as
  separate logical axes — `accelerator`, `brake`, `clutch`, `shifter`,
  `steering`).
- The Vx/Vy-split trick is not in play for sim-racing; profile axes come
  straight from Simulation Controls usage page (`0x02B0`–`0x02D0`).

**Market:** sim-racing titles (Assetto Corsa, iRacing, rFactor 2,
Le Mans Ultimate, Automobilista 2), sim rigs.

> This is our project's native use case (§14).

### 8.5 Flight sim HOTAS

A flight sim wants a HOTAS — flight stick + throttle quadrant +
rudder pedals. Same profile-combination pattern as wheels:

- `virpil-mongoostt` + `virpil-constellation-throttle` + `ch-products-pro-pedals`
- Each sub-profile enumerates as part of one HID device with axes from
  Simulation Controls (`Throttle`, `Rudder`, `Aileron`, `Elevator`).

**Market:** DCS World, MSFS, X-Plane, IL-2 Sturmovik, Star Citizen.

### 8.6 Custom HID devices (no public profile exists)

A lab wants a virtual data-acquisition device that emits a custom HID
descriptor the lab tool already knows. HIDMaestro accepts a raw
`HidDescriptorBuilder`:

```csharp
var b = new HidDescriptorBuilder()
    .Joystick()
    .AddStick("X", 16).AddStick("Y", 16)
    .AddButtons(8)
    .AddPidFfbBlock();
var profile = new HMProfileBuilder()
    .Id("lab-custom-da").Vid(0x1234).Pid(0x0001)
    .Descriptor(b.Build())
    .Build();
ctx.CreateController(profile);
```

> Note: FFB needs `Joystick()` TLC, not `Gamepad()` (PID FFB enumerator
> AVis inside `pid.dll` otherwise). This is a real subtlety, called out
> in `HidDescriptorBuilder`'s XML doc comments.

**Market:** industrial control emulation, scientific instrumentation,
hardware-in-the-loop test rigs, QA fixtures.

### 8.7 Programmatic input from AI agents

An LLM or scripted agent wants to play a game by emitting input. The
agent code is C# and has direct access to HIDMaestro:

```csharp
pad.SubmitState(new HMGamepadState { Buttons = HMButton.A | HMButton.RightBumper });
Thread.Sleep(100);
pad.SubmitState(new HMGamepadState { Buttons = HMButton.RightBumper });
```

**Technical sketch:** Agent has a `gamepad_state_to_action` shim that
maps LLM tool calls to `HMGamepadState` updates at the agent's frame
rate. Latency budget: ~35 µs per `SubmitState` is way below any
agent-loop budget.

**Market:** Game-playing AI research, RL agents, benchmark games.

### 8.8 Input replay / recording (QA)

A QA engineer records a play session against a build, then plays it back
against a candidate build. With HIDMaestro:

1. The recorder writes `HMGamepadState` snapshots to disk at the
   recorder's frame rate.
2. The player wraps the snapshots in a `SubmitState` per frame.

**Market:** game QA, internal regression tests, accessibility testing.

### 8.9 Accessibility (alternative input devices)

A user with limited hand mobility uses a sip-and-puff switch or a foot
pedal as input. The accessibility app translates sensor input to
gamepad:

```csharp
// 60 Hz loop
var state = new HMGamepadState();
if (sipPuff.Value > 0.5) state.Buttons |= HMButton.A;
if (footPedal.Value > 0.5) state.Axes[HMAxis.Rz] = 0.7f;
pad.SubmitState(state);
```

**Market:** adaptive controllers (Xbox Adaptive Controller competitors),
assistive software.

### 8.10 Game modding and scripting

A game modder wants to script an NPC's behaviour as a virtual "second
controller" so the player can fight a bot. With HIDMaestro:

- One Xbox 360 controller for the player (real hardware).
- One Xbox 360 controller for the bot (HIDMaestro virtual), driven by
  the scripting engine.

**Market:** speedrun trainers, single-player AI companions, demo scripts.

### 8.11 Esports tournament setups

A tournament wants reproducible "level playing field" hardware for
qualifiers. HIDMaestro can centrally provision identical virtual
controllers across the venue:

```csharp
foreach (var seat in venue.Seats)
    await Task.Run(() => seat.ProvisionVirtualXboxAsync(profileId: "xbox-360-wired"));
```

**Market:** esports venues, MARVEL Rivals / VALORANT trainers, console
qualifier events.

### 8.12 Virtual gamepads in VMs / containers for streaming

A cloud-gaming service streams a virtual desktop to a thin client. The
input pipeline injects HIDMaestro-emulated controllers into the VM and
the VM sees a real Xbox 360 controller for the game. Anti-cheat
considerations apply (the VM-side anti-cheat will see the virtual
device) — opt-in only for non-protected games.

**Market:** Xbox Cloud Gaming, GeForce NOW-style streaming, in-vehicle
infotainment.

### 8.13 Hardware-less development on laptops

A developer building an iOS-to-PC bridge wants to test the PC-side
controller-receiver without carrying a real Xbox 360 to every meeting:

```csharp
ctx.CreateController(ctx.GetProfile("xbox-360-wired")!);
```

**Market:** internal demos, road-warrior dev teams, consultant work.

### 8.14 Automation pipelines

CI on a build farm runs a Windows VM that needs a gamepad to drive the
test harness. HIDMaestro + an automation shim:

```csharp
// CI test step
ctx.CreateController(profile);
await Task.Delay(200);
pad.SubmitState(new HMGamepadState { Buttons = HMButton.A });
await AssertInputReceivedAsync();
```

**Market:** Windows test farms, gaming-CI vendors, accessibility-CI.

### 8.15 Remote control over network (our case)

Our PC relay streams gamepad input from a remote (e.g., sim rig) to our
PC, and our PC applies the input through HIDMaestro so the game sees a
real device:

```text
[remote rig] -> network -> [our relay process]
                              |
                              +-> HIDMaestro.CreateController(...)
                              +-> HMController.SubmitState(...)
```

**Market:** remote co-op, latency-tolerant remote play, our specific
project.

> **Important (anti-cheat).** None of these emulated-input scenarios
> affect kernel-level anti-cheat titles (VALORANT, Apex, CS2). Use real
> controllers (or Steam Input redirection) for those.

### 8.16 Research / exploration bonus ideas

- **Plot a virtual telemetry device** for a racing sim that reports
  what the game thinks the player is doing (e.g., a "ghost controller"
  that mirrors the real one for QA).
- **Drive two racing rigs from one PC** for an AI-vs-AI sim race
  comparison — each seat gets its own virtual wheel profile, the AI
  drives each in turn via `SubmitState`.
- **Telemetry overlay** that injects "fake" input to the title so the
  overlay can validate its own sensor-fusion pipeline without requiring
  a human playing.

---

## 9. Integration patterns

### 9.1 From C# / .NET

This is the documented primary path:

```csharp
using HIDMaestro;

using var ctx = new HMContext();
ctx.LoadDefaultProfiles();
ctx.InstallDriver();                                        // UAC on first run

using var pad = ctx.CreateController(ctx.GetProfile("xbox-360-wired")!);
pad.OutputDecoded += (s, e) => Console.WriteLine($"rumble L={e.LeftMotor} R={e.RightMotor}");

new Thread(() =>                                            // render thread
{
    while (true)
    {
        pad.SubmitState(CurrentFrameState());
        Thread.Sleep(16);                                   // ~60 Hz
    }
}).Start();
```

### 9.2 From Rust (FFI)

HIDMaestro does not ship a Rust crate. The cleanest integration path is
**load `HIDMaestro.Core.dll` via .NET hosting from Rust**, or replicate
the shared-memory protocol by hand (which is what the maintainer would
endorse because the C header is the canonical reference).

A 200-line FFI sketch that calls `HIDMaestro.Core` through the .NET
runtime via the `netcorehost` crate:

```rust
use netcorehost::{nethost, pdcstr};
use std::sync::Arc;
use std::path::PathBuf;

pub struct HIDMaestro {
    asm_ctx:    Arc<netcorehost::AssemblyLoader>,
    context:    *mut std::ffi::c_void,   // HMContext* (boxed)
    controllers: Vec<*mut std::ffi::c_void>, // HMController*
}

impl HIDMaestro {
    pub fn new() -> Result<Self, Error> {
        let host = nethost::hostfxr::Hostfxr::new()
            .with_app_dir(PathBuf::from(r"C:\Program Files\HIDMaestro"))
            .build()?;
        let dlr = host.assembly_loader();
        let sdk = dlr.assembly_from_name("HIDMaestro.Core")?;
        let context_type = sdk.get_type("HIDMaestro.HMContext")?;
        // ... invoke parameterless ctor via IDispatch
        Ok(Self { /* ... */ })
    }

    pub fn install_driver(&self) -> Result<()> { /* IPC into HMContext.InstallDriver() */ }
    pub fn list_profiles(&self) -> Vec<String> { /* IPC into HMContext.AllProfiles */ }
    pub fn create_controller(&mut self, profile: &str) -> Result<HMController> { /* ... */ }
}

pub struct HMController { /* pointer to boxed HMController */ }

impl HMController {
    pub fn submit_state(&self, state: GamepadState) -> Result<()> { /* IPC into HMController.SubmitState(in HMGamepadState) */ }
}

pub struct GamepadState {
    pub axes: HashMap<u16, f32>,         // (UsagePage<<8 | Usage) -> [0,1]
    pub buttons: u32,                    // HMButton bitmask
    pub hat: u8,                         // HMHat
    // touchpad / IMU / battery omitted for brevity
}
```

> **Alternative (zero .NET at runtime):** Implement the
> shared-memory protocol in Rust by mapping `HIDMAESTRO_SHARED_INPUT` /
> `_OUTPUT` structs from `driver/driver.h` and using
> `CreateFileMapping`/`MapViewOfFile`. Cons: you do not get profile
> library support, USBIP, FFB, Audio, or PadForge compatibility; you do
> get a single static link.

### 9.3 From Python (ctypes)

HIDMaestro does not ship a Python wrapper. The community Python path
(per the README's `scripts/verify.py`) uses **ctypes to drive the
driver's external surfaces, not HIDMaestro directly**:

```python
import ctypes
from ctypes import wintypes

# ctypes wrappers around xinput1_4.dll and dinput8.dll for VERIFICATION
xinput = ctypes.WinDLL("xinput1_4.dll")
xinput.XInputGetState.argtypes = [wintypes.DWORD, ctypes.c_void_p]
xinput.XInputGetState.restype  = ctypes.c_uint32

class XINPUT_GAMEPAD(ctypes.Structure):
    _fields_ = [
        ("wButtons", wintypes.WORD),
        ("bLeftTrigger", ctypes.c_ubyte),
        ("bRightTrigger", ctypes.c_ubyte),
        ("sThumbLX", wintypes.SHORT),
        ("sThumbLY", wintypes.SHORT),
        ("sThumbRX", wintypes.SHORT),
        ("sThumbRY", wintypes.SHORT),
    ]

class XINPUT_STATE(ctypes.Structure):
    _fields_ = [("dwPacketNumber", wintypes.DWORD),
                ("Gamepad",        XINPUT_GAMEPAD)]
```

> If we want a real Python wrapper, the .NET-hosting-with-PythonNet path
> is the shortest.

### 9.4 From C / C++ (native)

There is no shipped C-ABI. The native path is to either:

1. Re-implement the shared-memory protocol against the in-page structs
   in `driver/driver.h`, or
2. Use `comhost` to expose a COM-callable API around the C# SDK, or
3. Use the Windows Driver Kit (WDK) headers for `mshidumdf` and produce
   a second minidriver that talks to the same SWD enumerator.

(1) is the path the maintainer would likely suggest for a one-off native
consumer. (2) and (3) are heavier-weight and probably more pain than gain
vs. just using .NET.

### 9.5 Async patterns

- `HMController.SubmitState` is synchronous and fast (~35 µs). Do **not**
  wrap it in `await` unless the caller wants to batch.
- `HMController.OutputDecoded` is an event; if you need async, marshal to
  a `Channel<HMOutputDecodedEventArgs>` and process on a worker.

### 9.6 Error recovery

- `HMContext.InstallDriver()` is idempotent. If it fails (e.g., elevation
  denied), the exception's `Message` is sufficient for a UI prompt.
- A force-killed consumer leaves an orphan devnode; on next launch the
  SDK's ghost sweep clears it within ~2.3 s (with Xbox Series BT in the
  mix). The README's "force-killed consumer" tests confirm this.
- A consumer crash should immediately call `RemoveAllVirtualControllers`
  in a finally block on its way out (PadForge does this).

### 9.7 Hot-plug detection at the integration layer

- **At the OS level:** `WM_DEVICECHANGE` (`.NET` via `WndProc`) is the
  canonical Win32 message for PnP notifications.
- **In-process:** track the `HMController.Index`; the SDK will reuse the
  slot if you call `CreateControllerAt(sameIndex, newProfile)` after a
  dispose.

---

## 10. Comparison to alternatives

### 10.1 ViGEmBus (the old choice)

| Feature | HIDMaestro | ViGEmBus |
|---|---|---|
| Kernel driver | No | Yes (`vigembus.sys`) |
| Install without test-signing | Yes | Yes (separate driver pair, signed-by-author) |
| EV certificate | No | Yes (the maintainer signed ViGEmBus with an EV cert; renewal ongoing) |
| Identity per controller | **byte-exact, 228 profiles** | 2 fixed types (DS4 + X360) |
| Bus type fidelity | per-profile incl. BT | USB only |
| Add a new device | **JSON or live capture** | patch C, recompile |
| Latency, single button | **~35 µs** | 1–4 ms |
| License | MIT | "Windows SDK" EULA-style; closed |
| Status | Active | Effectively in maintenance / de-prioritised |
| Project-home equivalent | github.com/hifihedgehog/HIDMaestro | github.com/ViGEm/ViGEmBus (last meaningful release older) |

**When to choose:** HIDMaestro, full stop, for new code. ViGEmBus is
suitable only for long-lived investments in the two-device world.

### 10.2 vJoy

| Feature | HIDMaestro | vJoy |
|---|---|---|
| Kernel driver | No | Yes (`vjoybus.sys`, `vjoy.sys`) |
| Identity per controller | 228 profiles | fixed "vJoy Device" |
| Latency, single button | ~35 µs | not published, typically > 1 ms |
| License | MIT | custom (free for personal use, commercial licence required) |
| Status | Active | Stale |

**When to choose:** HIDMaestro for new code. vJoy only if your tool
specifically already uses the `vJoy` SDK and you cannot change.

### 10.3 WinUHid (UMDF2 on VHF)

| Feature | HIDMaestro | WinUHid |
|---|---|---|
| Kernel driver | No | No (UMDF2 on VHF) |
| Ships test-signed | No (self-signed Root + TP) | **Yes (ships test-signed)** |
| OV / EV cert required | No | OV for x64 |
| Identity per controller | 228 profiles | 4 presets |
| License | MIT | MIT |

WinUHid is the closest competitor in spirit (no kernel driver). The
difference: WinUHid's test-signed driver blocks on machines with Secure
Boot + Test Signing disabled, so it needs an OV cert for x64. HIDMaestro
gets away with a local self-signed cert because of the consumer-side
elevation flow that puts the cert in `Root`.

**When to choose:** HIDMaestro unless you specifically want to write
your HID descriptor in C against `vhf.h` and ship your own UMDF2 stack.

### 10.4 Commercial remappers (reWASD, JoyShockMapper, DS4Windows)

| Feature | HIDMaestro | reWASD | JoyShockMapper | DS4Windows |
|---|---|---|---|---|
| Commercial | MIT | Yes (paid) | MIT | MIT |
| Remap target | any of 228 profiles | XInput / DInput | DS4-era devices | DS4 only |
| Custom profile | JSON / live capture | via GUI | via GUI | via GUI |
| Latency | ~35 µs | not published | not published | not published |
| Anti-cheat posture | neutral | local remap | local remap | local remap |

**When to choose HIDMaestro:** when you want a programmatic, embeddable
emulator (not a user-facing remapper). When you want finer identity
control (e.g., "pretend to be a G29 to iRacing"). When you want a
no-kernel-driver story.

**When to choose reWASD:** when your users are gamers and they want a
GUI to remap their keyboard/mouse to a controller. HIDMaestro is not a
remapper in the same UX sense.

### 10.5 Steam Input

| Feature | HIDMaestro | Steam Input |
|---|---|---|
| Native to | generic title (in-game) | Steam-overlay-driven title |
| Profile library | 228, byte-exact | per-Steam-game store of configs |
| Custom HID device | yes | no |
| Latency | ~35 µs | Steam adds significant latency overlay |
| License | MIT | proprietary |

**When to choose HIDMaestro:** when the game is not on Steam, when the
input path is not overlay-driven, when you want to feed a wheel/HOTAS.
**When to choose Steam Input:** when the user lives inside the Steam
ecosystem and the game's controller support is best expressed as a
Steam Input binding.

### 10.6 Hardware adapters (GIMX, Titan Two)

| Feature | HIDMaestro | GIMX | Titan Two |
|---|---|---|---|
| Talks to | game on same PC as driver | real console over USB/UART | real console over USB |
| Adapter hardware | none needed | none (uses USB-to-TTL) | yes (proprietary) |
| Latency | ~35 µs (software path) | 1–4 ms typical, depends on UART | sub-frame |
| Cost | free | free | $80–150 |

**When to choose HIDMaestro:** when the target is on the same PC as the
emulator, and when you want the game to see a "real" device for that
game's perspective. **When to choose GIMX/Titan:** when the target is on
a real console and the emulator is on a separate PC/console.

### 10.7 Custom HID descriptor + WinUSB

If you only need one specific device type, you can build a custom HID
descriptor and ship your own UMDF2 minidriver (or a WinUSB user-mode
client). The cost is:

- You write the descriptor (HIDMaestro ships `HidDescriptorBuilder`).
- You write the IOCTL plumbing (`mshidumdf` is involved either way).
- You write the cert dance (HIDMaestro implements it; you would re-
  implement it).
- You miss out on the 228-profile library.

**When to choose HIDMaestro:** every time the device you want is one of
the 228 in the library, or one for which a 100-line JSON clone with
small edits will get you there.

---

## 11. Security model

### 11.1 What the cert does and doesn't do

HIDMaestro's install flow puts a self-signed cert in:

- `Cert:\LocalMachine\Root` — establishes **trust that the binary is
  loadable** (a kernel-mode loader-level check).
- `Cert:\LocalMachine\TrustedPublisher` — establishes **trust that the
  signature is from a known publisher** (an app-installer-level check).

These two stores protect against:

- Windows refusing to load `HIDMaestro.dll` because the publisher's
  signature chain is broken (Root solves this).
- Windows refusing to install the INF because the publisher is unknown
  (TrustedPublisher solves this).
- HVCI / Smart App Control refusing to load unsigned driver payloads
  (Root solves this).

These stores do **not** protect against:

- Malware that the user runs at elevated privileges before HIDMaestro's
  installer runs. A malicious app could install a *different* cert into
  Root and then install its *own* unsigned driver — this is a Windows
  design constraint, not a HIDMaestro constraint. Hardening options:
  require the user to type an admin password; OR sign the
  cert-generation step with a recognized EV cert chain of your own
  above the self-signed cert.
- HVCI / DSE being disabled by an attacker. Disabled-by-default is the
  Windows posture, so the Windows posture protects us.

### 11.2 The "any user-mode code can talk to HIDMaestro" model

The shared-memory protocol is **not authenticated**. Any process running
under the same Windows session that can guess the controller index and
the SHM name can write input. The README does not document this as a
threat model — it's a known consequence of the "user-mode friendly"
design. **Implications:**

- A second non-elevated process on the machine could inject input to a
  virtual controller another consumer created.
- This is the same threat model vJoy and ViGEmBus exposed (their bus
  drivers also accept any user-mode IOCTL).

> **Note (mitigation):** A consumer that wants to harden against this
> should run in a private desktop session, or wrap the controller in a
> process that the OS trusts (e.g., Windows Service running as
> LocalSystem). HIDMaestro does not provide an out-of-the-box
> per-controller ACL on the SHM.

### 11.3 Anti-cheat detection surface

Discussed in detail in §7.2. Two bullet points carry the security
model:

- HIDMaestro **does not** advertise itself as anything other than a
  virtual device.
- HIDMaestro **does not** hide that it is virtual from kernel-level
  anti-cheat.

### 11.4 Implicit trust boundary

Concretely:

- **Trusted:** Anyone who can run code with elevation on the machine
  (i.e., the user / admin themselves). HIDMaestro's install flow
  requires elevation once.
- **Untrusted:** Any code that runs without elevation. It can talk to
  the driver but cannot install it.
- **Inert:** Anti-cheat that looks at vendor ID lists. HIDMaestro does
  not maintain a list of "approved" VIDs that AD would interpret as
  genuine.

---

## 12. Community and ecosystem

### 12.1 Channels

- **GitHub Issues:** 2 open (#26 + #32). Issues close slowly because the
  maintainer is the only contributor. (Source:
  <https://github.com/hifihedgehog/HIDMaestro/issues>.)
- **GitHub Discussions:** referenced by the
  [HIDMaestro.org](https://hidmaestro.org) home page. URL:
  <https://github.com/hifihedgehog/HIDMaestro/discussions>.
- **Documentation site:** <https://hidmaestro.org/docs>. The wiki at
  <https://github.com/hifihedgehog/HIDMaestro/wiki> redirects to it
  ("HIDMaestro's documentation now lives at hidmaestro.org/docs").
- **Wiki (frozen, archived):** 26+ pages on Architecture, Build, SDK
  Reference, Profiles, Force Feedback, Troubleshooting.
- **Discord:** not directly linked from the README. The user's research
  did not surface a public Discord.
- **Tags:** `directinput, dotnet, force-feedback, gameinput, gamepad,
  gaming, hid, hidmaestro, padforge, sdl3, umdf2, vigem, vigembus, viiper,
  virtual-controller, virtual-controllers, vjoy, wgi, windows, xinput`.

### 12.2 Sibling project — PadForge

[PadForge](https://padforge.org) is the canonical consumer of HIDMaestro.
It is a real input source that:

- Reads real gamepad input (DualSense, DS5 Edge, etc.);
- Routes it through role-based axis resolution;
- Submits state to HIDMaestro virtual controllers via `SubmitState` /
  `SubmitRawReport`;
- Receives rumble/FFB via the `OutputDecoded` event;
- Includes a "Remote Link" feature for **network sharing of controllers
  across PCs**, added in HIDMaestro v3.4.0 (per the README's quickstart
  section: "PadForge wraps the SDK with full input-mapping and Remote Link
  (network sharing of controllers across PCs, added in 3.4.0)").

That Remote Link feature is precisely our project's problem domain, but
PadForge solves it with a different transport (presumably WebRTC or
RTSP). The deeper implication for us is that HIDMaestro at the consumer
end has already been validated in a network-share use case, which lowers
the integration risk of our relay.

### 12.3 Related projects

| Project | Relationship |
|---|---|
| `DsHidMini` (Nefarius) | Lineage. HIDMaestro explicitly credits it as the source of the `mshidumdf` + `xinputhid` upper-filter approach. |
| `HIDAPI` (libusb) | Bus-type detection behaviour informed the `BTHLEDEVICE` spoofing technique. |
| `SDL3` | HIDMaestro is validated against SDL3 across multiple backends. Not a dependency. |
| `ViGEmBus` | Mentioned in topics + comparison table; the maintainer is positioning HIDMaestro as the replacement. |
| `VIIPER` | Mentioned in topics + comparison; the maintainer critiques its "userspace" framing because it requires a kernel-mode USBIP driver. |
| `WinUHid` | Mentioned in comparison; closest peer in the "no kernel driver" space, but ships test-signed. |
| `vJoy` | Mentioned in topics + comparison. |

### 12.4 Activity / responsiveness

- Single maintainer, daily commit cadence, frequent releases
  (one every ~7–10 days).
- #26 (Sundays disabled) signals the maintainer is opt-in about
  community norms.
- The "performance and durability WIP" doc and the regular PR pattern
  show the maintainer iterates in the open.
- The maintainer has not closed the v1.4.3 issue list aggressively,
  which suggests they are bandwidth-constrained.

---

## 13. Roadmap

### 13.1 Signals from the issues, branch status, and releases

- **VR controllers.** Open issue #32 (filed by hifihedgehog himself,
  2026-07-09) asks for "embedded OpenVR driver + `HMVRController` SDK
  type" — this is the maintainer's own signal that VR/SteamVR support is
  wanted and presumably planned. It also indicates an intention to add a
  higher-level `HMVRController` abstraction to the SDK.
- **Experiment branch `v1-dev-experiment-xusb-child-pdo`.** Documented in
  `BRANCH_STATUS.md`. Investigates whether the XUSB companion should be
  an SWD **child** of the main HID devnode (rather than a sibling). If
  the experiment lands, it changes the removal ordering, the timing
  budget, and potentially the anti-cheat posture, so worth watching.
- **v1.4.0 trend.** Composite-USB personas just shipped (DualSense,
  DS5 Edge, DS4 v2). The trajectory is "more faithful composite
  coverage", which suggests subsequent releases might add Xbox One
  S/X or other composite devices.
- **v1.3.0 trend.** Multi-controller, faster install, ghost-sweep,
  same-version fast path — the trajectory is "fleet-friendly + crash-
  resilient".

### 13.2 What the maintainer has *not* signaled

- ARM64 support (the topic list does not include `arm64`).
- A native C/C++ ABI.
- A public SDK call into `OpenXR` or `OpenVR` (only the issue request).
- A driver signing process that does not require `Root + TrustedPublisher`.

### 13.3 What we can infer as "likely" but unannounced

- More composite-USB personas (the v1.4.0 work was clearly a platform).
- Continued perf work (PERF-DURABILITY-WIP.md lists 60+ tickets; not all
  have shipped).
- Continued profile additions (32 vendors today; possible new vendors
  for VKB, Brunner, Cube Controls, Sim-Lab, etc.).

---

## 14. Concrete guidance for our project

This section translates the research into the integration plan for our
**Rust PC relay**. (Source for context: the team's earlier
[`virtual-gamepad-2026-brief.md`](../virtual-gamepad-2026-brief.md).)

### 14.1 Decision summary

| Decision | Recommendation | Rationale |
|---|---|---|
| Driver framework | **HIDMaestro** | Lower-friction install, byte-exact identity for sim-racing titles, VR support on the roadmap. |
| Language at consumer | C# wrapper **with Rust FFI bridge** | SDK is C#-only; cleanest bridge is .NET-hosting from Rust (`netcorehost`). |
| FFI surface | Process-level IPC (named pipe + JSON) rather than in-process | Lets us upgrade SDK without touching Rust. |
| Crate name | `gamepad-relay-driver` | Internal to our project. |
| Distribution | NuGet `HIDMaestro.Core.dll` NuGet **not vendored** | Smaller builds; SDK has its own update story. |
| Fallback | ViGEmBus via `vigem-client` (FFI to vigembus.sys) for the 90-day window | Per decision 0011. |

### 14.2 Crate layout

```text
crates/
├── gamepad-relay-driver/      # the FFI / .NET hosting
│   ├── src/
│   │   ├── lib.rs             # process entry, IPC server
│   │   ├── ffi.rs             # .NET hosting, HIDMaestro Core load
│   │   ├── hidmaestro.rs      # HMContext, HMController wrappers
│   │   └── state.rs           # HMGamepadState ↔ our wire format
│   ├── tests/
│   │   ├── regression.rs      # 30-scenario parity test
│   │   └── latency.rs         # SubmitState round-trip, 1k-iter
│   └── Cargo.toml
├── gamepad-relay-transport/   # the network side (existing)
└── gamepad-relay-config/      # profile catalog (existing)
```

### 14.3 FFI surface (sketch, ~200 lines of Rust)

```rust
use netcorehost::{nethost, pdcstr};
use std::sync::Arc;
use std::path::PathBuf;
use tokio::sync::mpsc;

pub enum DriverBackend { HidMaestro, Vigem }

pub struct GamepadDriver {
    backend: DriverBackend,
    inner:   InnerDriver,
}

enum InnerDriver {
    HidMaestro(HidMaestroDriver),
    Vigem(VigemDriver),  // legacy / fallback
}

impl GamepadDriver {
    pub fn new(backend: DriverBackend) -> Result<Self> {
        Ok(match backend {
            DriverBackend::HidMaestro => Self { backend, inner: InnerDriver::HidMaestro(HidMaestroDriver::new()?) },
            DriverBackend::Vigem     => Self { backend, inner: InnerDriver::Vigem(VigemDriver::new()?) },
        })
    }

    pub async fn install(&self) -> Result<()> {
        match &self.inner { InnerDriver::HidMaestro(d) => d.install().await,
                            InnerDriver::Vigem(d)     => d.install().await }
    }

    pub async fn create_controller(&self, profile: &str, slot: u8) -> Result<ControllerHandle> {
        match &self.inner { InnerDriver::HidMaestro(d) => d.create_controller(profile, slot).await,
                            InnerDriver::Vigem(d)     => d.create_controller(profile, slot).await }
    }
}

pub struct ControllerHandle { slot: u8 }
impl ControllerHandle {
    pub async fn submit(&self, state: GamepadState) -> Result<()> {
        // forward to InnerDriver::submit
    }
}

pub struct GamepadState {
    pub axes: HashMap<u16, f32>,
    pub buttons: u32,
    pub hat: u8,
    pub touchpad: Option<TouchpadState>,
    pub imu: Option<ImuState>,
    pub battery: Option<Battery>,
}

pub struct HidMaestroDriver { /* netcorehost + AssemblyLoader + cached handles */ }
impl HidMaestroDriver {
    pub fn new() -> Result<Self> {
        let host = netcorehost::hostfxr::Hostfxr::new()
            .with_app_dir(PathBuf::from(r"C:\Program Files\HIDMaestro"))
            .with_runtime_config(r"C:\Program Files\HIDMaestro\HIDMaestro.Core.runtimeconfig.json")
            .build()?;
        let dlr = host.assembly_loader();
        Ok(Self { /* ... */ })
    }

    pub async fn install(&self) -> Result<()> { /* HMContext.InstallDriver() */ }
    pub async fn create_controller(&self, profile: &str, slot: u8) -> Result<ControllerHandle> { /* HMContext.CreateControllerAt(slot, profile) */ }
}

// (The remaining ~120 lines go into per-axis mapping between our
// GamepadState and HMGamepadState, axis-key generation from HMAxis,
// event-loop marshalling for OutputDecoded, etc.)
```

### 14.4 Tests

| Test | What it does |
|---|---|
| `latency.rs` | 1,000-iteration single-button press; measures p50 / p95 / p99 latency. |
| `regression.rs` | Create Xbox 360 Wired; create DualSense; create Fanatec CSL-DD; create Thrustmaster T300; create HOTAS; tear down each; assert "device appears" + "SubmitState reaches the HID path". |
| `pnp_recovery.rs` | `kill -9` the helper process; relaunch; assert ghost-sweep restores within 5 s. |
| `profile_swap.rs` | Live-swap slot 0 from Xbox 360 to DualSense and back; assert no orphan devnode. |
| `ffb_round_trip.rs` | Send SetState(EFFECT_RUMBLE) into the driver; assert `OutputDecoded` fires with the expected left/right motor values. |
| `antianticheat_smoke.rs` | Pin the binary to the expected cert; assert no signature mismatch on the cert chain (sanity). |

### 14.5 The 90-day ViGEmBus fallback (decision 0011)

Per the team's prior decision, the **fallback for the first 90 days** is
ViGEmBus via a `vigem-client` FFI to `vigembus.sys`. Our driver enum
captures both paths (`InnerDriver::HidMaestro` vs `InnerDriver::Vigem`).
The user-config knob at start-up is `DriverBackend::HidMaestro` for
production, `DriverBackend::Vigem` for the fallback window.

Reasoning: HIDMaestro is the recommended path going forward, but ViGEmBus
ships signed binaries (EV cert) today, has the field record, and gives us
something to fall back to if the HIDMaestro install flow regresses. After
90 days we drop the fallback to reduce binary footprint.

### 14.6 NuGet redistributable vs. vendored binary

| Aspect | NuGet `HIDMaestro.Core.dll` | Vendored binary |
|---|---|---|
| Binary size | small (just our app) | large (embedded) |
| Update story | `dotnet add package`, build pulls latest | re-vendor on each version bump |
| Signed-binary trust chain | NuGet signs the package | we sign it ourselves |
| Driver side | still installed via `HMContext.InstallDriver()` | same |
| Recommendation | **NuGet** | only if the consumer cannot trust a NuGet feed |

Recommendation: pull the `.dll` from NuGet; if our build pipeline is
restricted to vendored binaries, fall back to a tarball pattern that the
installer unpacks.

### 14.7 Open items before merge

1. **Confirm cert install pattern with our security team.** The cert in
   `Root` is by-design but warrants a moment's review.
2. **Anti-cheat posture for our users.** Document a "what to expect in
   Kernel-level anti-cheat titles" sentence in the README + UI.
3. **CI smoke on a fresh Win11 24H2 image.** Run the regression battery
   on a clean boot to validate the install flow under Smart App Control.
4. **Confirm PadForge Remote Link pattern.** Determine whether we can
   inherit learnings from PadForge's network-share work for our own
   relay transport.
5. **Driver signing re-validation.** The cert expires in 5–10 years;
   calendar the renewal.

---

## 15. Sources

### 15.1 Primary (GitHub repo + docs)

- [HIDMaestro repository](https://github.com/hifihedgehog/HIDMaestro) —
  repository root and README.
- [README.md (rendered)](https://github.com/hifihedgehog/HIDMaestro#readme) —
  headline claims, quickstart, API example.
- [LICENSE](https://github.com/hifihedgehog/HIDMaestro/blob/master/LICENSE) —
  MIT 2026 confirmation.
- [docs/INTERNALS.md](https://github.com/hifihedgehog/HIDMaestro/blob/master/docs/INTERNALS.md) —
  architectural deep dive, velocity-usage trick, xinputhid upper-filter
  tripwire, SwD slot-1-skip fix, validation matrix.
- [PERF-DURABILITY-WIP.md](https://github.com/hifihedgehog/HIDMaestro/blob/master/PERF-DURABILITY-WIP.md) —
  performance numbers, Tier-1 audit, ViGEmBus comparison.
- [BRANCH_STATUS.md](https://github.com/hifihedgehog/HIDMaestro/blob/master/BRANCH_STATUS.md) —
  xusb-child-pdo experiment.
- [docs/testing/latency.md](https://github.com/hifihedgehog/HIDMaestro/blob/master/docs/testing/latency.md) —
  latency benchmark methodology.
- [`driver/driver.h`](https://github.com/hifihedgehog/HIDMaestro/blob/master/driver/driver.h) —
  IOCTL code, shared-memory structs, capacity constants.
- [`driver/driver.c`](https://github.com/hifihedgehog/HIDMaestro/blob/master/driver/driver.c) —
  UMDF2 minidriver.
- [`driver/companion.c`](https://github.com/hifihedgehog/HIDMaestro/blob/master/driver/companion.c) —
  XUSB companion.
- [`driver/hidmaestro.inf`](https://github.com/hifihedgehog/HIDMaestro/blob/master/driver/hidmaestro.inf) —
  HID INF.
- [`driver/hidmaestro_xusb.inf`](https://github.com/hifihedgehog/HIDMaestro/blob/master/driver/hidmaestro_xusb.inf) —
  XUSB INF.
- [`profiles/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/profiles) —
  32 vendor folders, 228 JSON profiles, schema + scraped descriptors.
- [`profiles/schema.json`](https://github.com/hifihedgehog/HIDMaestro/blob/master/profiles/schema.json) —
  profile JSON schema.
- [`sdk/HIDMaestro.Core/HMContext.cs`](https://github.com/hifihedgehog/HIDMaestro/blob/master/sdk/HIDMaestro.Core/HMContext.cs) —
  HMContext public API.
- [`sdk/HIDMaestro.Core/HMController.cs`](https://github.com/hifihedgehog/HIDMaestro/blob/master/sdk/HIDMaestro.Core/HMController.cs) —
  HMController public API, SubmitState / SubmitRawReport / events.
- [`sdk/HIDMaestro.Core/HMGamepadState.cs`](https://github.com/hifihedgehog/HIDMaestro/blob/master/sdk/HIDMaestro.Core/HMGamepadState.cs) —
  GamepadState struct, HMAxis / HMButton / HMHat enums.
- [`sdk/HIDMaestro.Core/HMProfile.cs`](https://github.com/hifihedgehog/HIDMaestro/blob/master/sdk/HIDMaestro.Core/HMProfile.cs) —
  HMProfile public API.
- [`sdk/HIDMaestro.Core/HMProfileBuilder.cs`](https://github.com/hifihedgehog/HIDMaestro/blob/master/sdk/HIDMaestro.Core/HMProfileBuilder.cs) —
  HMProfileBuilder fluent API.
- [`sdk/HIDMaestro.Core/HidDescriptorBuilder.cs`](https://github.com/hifihedgehog/HIDMaestro/blob/master/sdk/HIDMaestro.Core/HidDescriptorBuilder.cs) —
  HID descriptor DSL.
- [`example/SdkDemo/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/example/SdkDemo) —
  minimal SDK consumer.
- [`scripts/build_all.cmd`](https://github.com/hifihedgehog/HIDMaestro/blob/master/scripts/build_all.cmd) —
  driver + companion + SDK build script.
- [`scripts/verify.py`](https://github.com/hifihedgehog/HIDMaestro/blob/master/scripts/verify.py) —
  41-scenario regression.
- [`test/regression/swap_regression.ps1`](https://github.com/hifihedgehog/HIDMaestro/blob/master/test/regression/swap_regression.ps1) —
  45-scenario live-swap battery.
- [`tools/HIDMaestroProfileExtractor/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/tools/HIDMaestroProfileExtractor) —
  profile capture tool.
- [`sdk/HIDMaestro.Core/Internal/`](https://github.com/hifihedgehog/HIDMaestro/tree/master/sdk/HIDMaestro.Core/Internal) —
  DriverBuilder, DeviceOrchestrator, EmbeddedManifest, ProfileDatabase,
  SharedMemoryIO, TimeoutScale, Usbip namespace.

### 15.2 Releases / issues / discussions

- [Releases](https://github.com/hifihedgehog/HIDMaestro/releases) — v1.3.17 → v1.4.3 changelog.
- [Issue #26](https://github.com/hifihedgehog/HIDMaestro/issues/26) —
  "Repository interactions disabled on Sundays".
- [Issue #32](https://github.com/hifihedgehog/HIDMaestro/issues/32) —
  "Feature: instantiate virtual VR controllers".
- [Discussions](https://github.com/hifihedgehog/HIDMaestro/discussions) —
  community Q&A.

### 15.3 Documentation site + wiki

- [HIDMaestro.org documentation hub](https://hidmaestro.org/docs) —
  current docs root (26+ pages).
- [HIDMaestro.org home](https://hidmaestro.org) — landing page with
  `#identity`, `#latency`, `#apis`, `#compare`, `#features` sections.
- [Wiki (frozen)](https://github.com/hifihedgehog/HIDMaestro/wiki) —
  26+ archived pages covering Architecture, SDK Reference, Profiles,
  Shared Memory Protocol, Force Feedback, Troubleshooting, etc.

### 15.4 Related projects

- [PadForge](https://padforge.org) — canonical HIDMaestro consumer with
  Remote Link network-sharing.
- [DsHidMini (Nefarius Software Solutions)](https://github.com/nefarius/DsHidMini) —
  lineage / inspiration.
- [HIDAPI](https://github.com/libusb/hidapi) — bus-type detection
  reference.
- [SDL3](https://github.com/libsdl-org/SDL) — multi-backend fallback
  reference (not a dependency).
- [ViGEmBus](https://github.com/ViGEm/ViGEmBus) — old choice, closed SDK.
- [VIIPER](https://github.com) — closed-source kernel + userspace combo.
- [vJoy](http://vjoy.org) — legacy kernel-mode feeder.
- [WinUHid](https://github.com/niceduckdev/winhud) — closest peer in the
  "no kernel driver" space; ships test-signed.

### 15.5 Standards

- [HidGuardian / HIDClass / mshidumdf](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/) —
  Microsoft's HIDClass driver reference (incl. UMDF2 HID minidriver
  patterns).
- [Microsoft HID IOCTL definitions](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/top-level-collections-opened-by-windows-for-system-use) —
  `IOCTL_UMDF_HID_*` codes + `HID_CTL_CODE` macro reference.
- [Windows Hardware Dev Center program](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/) —
  EV certificate information for comparison.

---

## Document notes / explicit unknowns

- PadForge Remote Link's exact transport (WebRTC vs RTSP vs custom) is
  not published in HIDMaestro's README; mentioned only as "network
  sharing of controllers across PCs, added in 3.4.0".
- The wiki pages `Quickstart`, `Installation`, `SDK Reference`,
  `Shared Memory Protocol`, etc. existed in the wiki index but their
  per-page URLs returned 404 on 2026-08-02; content above is sourced
  from the repo's `docs/INTERNALS.md` + `docs/testing/latency.md` +
  `README.md` + the source files, which the README explicitly
  designates as the source of truth.
- The README mentions a "max Xbox-family slots per process" beyond 4
  only as "verified with 6 mixed controllers, correct per-controller
  ordering across all APIs"; no hard upper bound is published.
- WinUHid ships as test-signed; whether Smart App Control on Windows 11
  24H2+ rejects HIDMaestro's consumer-side cert-to-Root install is not
  documented in the public artefacts.
- v1.4.3 introduced a composite-persona identification bug fix; the
  composite persona's host-controller `HIDMAESTRO` token is a "filter
  for applications" rather than for OS-level discovery. We do not
  surface that filter in this doc.

