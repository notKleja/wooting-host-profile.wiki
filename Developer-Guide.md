# Developer Guide

Most users should install a release. This page is for contributors.

## Components

- `src/main.rs` — Rust HID agent, watcher, configuration, and CLI.
- `windows/WootingHostProfile.WinUI` — Windows WinUI 3 front end.
- `macos/WootingHostProfileApp.swift` — macOS SwiftUI front end.
- `docs/Protocol-and-Wootility-Compatibility.md` — protocol notes.

## Windows prerequisites

Stable Rust with rustfmt and Clippy, LLVM/libclang, .NET 9, and Visual Studio Build Tools/Windows SDK.

## Core verification

```powershell
cargo fmt --all -- --check
cargo test
cargo clippy --all-targets --release -- -D warnings
cargo build --release
```

Copy the release agent into `agent/windows`, then publish the WinUI project.

## macOS verification

Run `scripts/install-macos.sh` on a Mac. Verify enumeration, switching, reconnect behavior, sign-in startup, and Wootility coexistence on real hardware.

## Contribution rules

- Preserve user configuration.
- Never infer success without readback verification.
- Treat unknown WootDev ownership as unsafe for enforcement.
- Keep profile editing in Wootility.
- Add focused tests for parsers, validation, persistence, and IPC framing.
