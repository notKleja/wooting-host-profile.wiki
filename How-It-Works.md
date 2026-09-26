# How It Works

Wooting Switch has a native settings window and a shared Rust background agent that communicates with the keyboard over USB/HID.

## Startup and reconnect flow

1. Read the active onboard profile.
2. Read the profile remembered for the current OS.
3. Do nothing if they already match.
4. Otherwise activate and reload the requested profile.
5. Read the keyboard back to verify the result.
6. Release WootDev/RGB ownership.

## Profile names

The app tries live keyboard metadata, Wootility's local cache, its own last-known names, and finally generic P1–P4 labels. Only complete validated metadata replaces the cache.

## Process safety

- A per-user lock prevents two Wooting Switch processes from using HID at once.
- UI and watcher communication uses authenticated loopback IPC.
- Ports and tokens are scoped to the configuration path.
- Requests have strict size and time limits.
- Configuration changes use locking and atomic replacement.

## Wootility coexistence

Modern firmware exposes WootDev ownership in its heartbeat. While ownership is active or unknown, periodic enforcement stays paused. Cleanup attempts to release ownership on every exit path.

For byte-level details, see [[Protocol and Wootility Compatibility]].
