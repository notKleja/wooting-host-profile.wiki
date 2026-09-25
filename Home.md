# Wooting Switch

A native Windows and macOS companion that remembers one onboard Wooting profile per operating system and restores it after reconnect, wake, or a host/KVM switch.

## Documentation

- [[Protocol and Wootility Compatibility]]

## Key behavior

- Reads profile names directly from keyboard metadata, with browser/cache/generic fallbacks.
- Uses the modern Wootility-aligned switch sequence on ARM and multi-report devices.
- Falls back to legacy commands on older firmware.
- Releases WootDev/RGB ownership after switching.
- Avoids profile enforcement while Wootility owns an active editing session.
