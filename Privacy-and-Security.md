# Privacy and Security

## Local by design

Wooting Switch does not require an account or cloud service. Runtime profile selection works offline. It does not intentionally collect or send keystrokes, profile contents, telemetry, browsing history, or account information.

## Local files

The app stores preferences, remembered profile numbers, and last-known profile names in a small configuration file. A rotating diagnostic log records connection and switching events.

## Wootility cache access

If live keyboard metadata is unavailable, the app may read Wootility's local browser storage to recover onboard names and count linked profiles. It copies LevelDB files to a temporary directory before reading and does not upload them.

## Local control channel

The UI and watcher communicate only over loopback. The channel uses a random 256-bit token, configuration-specific port selection, bounded requests, and timeouts.

## Release trust

Current builds are unsigned. Download only from this repository and compare `SHA256SUMS.txt`. Source and build instructions remain available for review.
