# Windows Distribution Stack — 2026 Brief

For a Rust tray app + kernel-adjacent driver + auto-update + Linux dev.

## 1. Installer

**WiX 4** is the mature 2026 cross-platform choice. Ships as a .NET CLI (`dotnet tool install --global wix`), runs natively on Linux, produces real `.msi`. WiX 4 (released stable 2024) dropped the .NET Framework dependency and the brittle MSBuild pipeline of v3.

Hand-write `Product.wxs`. Bundle support (`.exe` bootstrapper) handles prerequisites (VC++ redist, the driver artifacts). Custom UI for the "click to install the driver" step.

**Why not Inno Setup / NSIS**: both are Windows-only for building. We'd need a Windows runner for every installer build. With WiX 4 we can build the MSI from a Linux runner (or Windows — same `wix` CLI works on both).

**`cargo-wix`** is unmaintained for v4. Use the `wix` CLI directly.

**`cargo-bundle`** supports MSI/NSIS but its MSI output is barebones — no custom UI, no driver-install hooks, no signing pipeline.

## 2. Code signing

### User-mode signing — Azure Artifact Signing

**$9.99/mo Basic** (5,000 signatures, 1 profile). No HSM, no token. Keys live in Azure. Available to individual developers in US/Canada via passport + driver's license validation. Integrates with `signtool.exe azure-trusted-signing` and GitHub Actions via the official action.

### ~~Kernel-driver signing — EV cert~~ → not needed if HIDMaestro

HIDMaestro is a user-mode driver. It self-signs into Root + TrustedPublisher stores during install. **No EV cert, no $700/yr.**

If we ever needed a kernel driver again:
- **EV code-signing certificate**: $500–$1,000/yr (DigiCert, Sectigo, GlobalSign, SSL.com).
- **WHQL / Partner Center attestation**: EV cert + per-submission cost.
- **Azure Artifact Signing**: explicitly does NOT sign kernel drivers (Microsoft FAQ: "Artifact Signing doesn't issue EV certificates. There's no plan to issue EV certificates in the future.").

### Cross-platform signing tools

- **`osslsigncode`** on Linux — works for Authenticode signing of plain EXE/DLL, supports timestamping.
- **`jsign`** (Java-based) — cross-platform, supports PKCS#11 tokens and Azure Key Vault directly.

For our case, signing happens on a Windows runner in CI (where the Azure SDK + signtool are available). The Linux build step just produces the unsigned EXE.

## 3. Auto-update

**`self_update` + `zipsign`** is the 2026 pattern for Rust apps distributed via GitHub Releases.

- `jaemk/self_update` for the download / verify / apply.
- `zipsign` (Ed25519) for the signature on the release ZIP.
- The private key lives in GitHub Actions secrets; the public key is embedded in the client.

**2026 best practice pattern:**
1. GitHub Releases hosts `app.exe`, `app.exe.sig` (zipsign signature), `app.zip` (with metadata).
2. CI runs `zipsign` against the binary using the ed25519 key from secrets.
3. Client checks every N hours (or on launch) via `self_update::backends::github::Updater`.
4. Downloads `.zip`, verifies `.sig` with the embedded public key, applies atomic swap.
5. Rollback: keep `app.exe.bak`, restore on launch failure.
6. Staged rollout: minimum-version gate in the manifest so a buggy release doesn't reach 100% instantly.

## 4. Tray UI

**`trayicon`** is the 2026 pick. Pure Rust, cross-platform (Win32 `Shell_NotifyIcon` on Windows, AppKit on macOS, `StatusNotifierItem` on Linux). Active maintenance, good API, supports menu items, icons, click events.

`system-tray` is a newer alternative with a nicer async API but smaller community. `ksni` is Linux-only. Tauri tray mode is overkill.

For our case, `trayicon` covers status icon, latency indicator, "open dashboard" menu item, "check for updates" item, "quit" item. ~100 lines of code.

## 5. Process detection

**`sysinfo`** is the answer. Cross-platform, gives you `Process` records with name, pid, exe path, parent, CPU, memory. On Windows it wraps `EnumProcesses` / `NtQuerySystemProcessInformation`.

```rust
let mut sys = sysinfo::System::new_all();
sys.refresh_processes();
for (_, p) in sys.processes() {
    if p.name() == "ForzaHorizon5.exe" { /* ... */ }
}
```

Poll at 1Hz. CPU-cheap. For "is Forza running and which one?" — that's all we need.

The `windows` crate is what you reach for if you need to subscribe to process create/destroy events (Win32 WMI/ETW). Overkill for our case.

## 6. Windows config dirs

- **Per-user, small, non-shared** → `%APPDATA%` (`C:\Users\<user>\AppData\Roaming`) — survives uninstall, roams on domain accounts.
- **Per-user, large, cache** → `%LOCALAPPDATA%` (`C:\Users\<user>\AppData\Local`) — doesn't roam.
- **Per-machine, system-wide** → `%ProgramData%` (`C:\ProgramData`) — needs elevation.

**Recommendation:**
- Per-user settings → `%APPDATA%\GamepadRelay\config.toml`
- Runtime state (latency log, last-known-game) → `%LOCALAPPDATA%\GamepadRelay\`
- No per-machine config in v1.

Use the **`directories`** crate (returns the right path on every platform via `ProjectDirs`). `confy` adds TOML load/save on top; ~10 lines of config code.

## 7. Cross-compile from Linux — what actually works in 2026

**Yes, the whole pipeline is runnable end-to-end on Linux in 2026**, including signing. Pipeline:

1. **Build Rust binary**: `cargo zigbuild --target x86_64-pc-windows-msvc --release` on Linux. Uses Zig as the linker. Produces `app.exe`.
2. **Build MSI**: `wix build Product.wxs -o app.msi` — WiX 4 runs on Linux natively.
3. **Sign the MSI**: `signtool sign` on a Windows runner with Azure Artifact Signing credentials. Or `jsign` on Linux if we want to avoid the Windows runner.
4. **Upload to GitHub Releases**: `gh release create` from any platform.

GitHub Actions can do all of this. The simplest setup: a `windows-latest` runner handles the whole pipeline (build, sign, MSI, release). If we want to minimize Windows usage, a `ubuntu-latest` runner handles build + WiX, then hands off to a `windows-latest` runner just for signing.

## 8. Concrete recommendation

- **Installer:** WiX 4, hand-authored `Product.wxs`, built with `wix build` in CI.
- **User-mode signing:** Azure Artifact Signing, $9.99/mo Basic.
- **Kernel-driver signing:** not needed (HIDMaestro).
- **Auto-update:** `self_update` + `zipsign`, GitHub Releases backend, signed manifest, atomic swap with `.bak` rollback.
- **Tray UI:** `trayicon`.
- **Process detection:** `sysinfo`, 1Hz poll.
- **Config:** `directories` + `confy`.
- **Cross-compile:** `cargo zigbuild` for the EXE on Linux; Windows runner for the MSI build + signing + release.

**v1 annual cost: $120** (just Azure Artifact Signing).

## Sources

- [wixtoolset.org](https://wixtoolset.org/) — WiX 4
- [cargo-zigbuild](https://github.com/rust-cross/cargo-zigbuild) — cross-compile
- [Azure Artifact Signing](https://azure.microsoft.com/en-us/pricing/details/artifact-signing/) — pricing
- [Azure Artifact Signing FAQ](https://learn.microsoft.com/en-us/azure/artifact-signing/faq) — kernel signing limitation
- [self_update](https://github.com/jaemk/self_update) — auto-update
- [zipsign](https://crates.io/crates/zipsign) — Ed25519 signing
- [trayicon](https://crates.io/crates/trayicon) — tray UI
- [sysinfo](https://github.com/GuillaumeGomez/sysinfo) — process detection
- [directories](https://crates.io/crates/directories) — config dirs
- [jsign](https://github.com/ebourg/jsign) — cross-platform signing
- [osslsigncode](https://sourceforge.net/projects/osslsigncode/) — Linux signing
- [Sectigo EV pricing](https://cheapsslweb.com/code-signing/sectigo-ev-code-signing-certificate) — EV cert cost reference
- [DigiCert code signing](https://www.digicert.com/signing/code-signing-certificates) — EV cert cost reference
