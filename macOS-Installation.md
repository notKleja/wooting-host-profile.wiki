# macOS Installation

The macOS SwiftUI app is currently distributed as source and must be built on a Mac. It is not yet signed or notarized.

## Requirements

- A recent macOS version.
- Xcode Command Line Tools.
- Stable Rust from [rustup.rs](https://rustup.rs/).
- A supported Wooting keyboard with onboard profiles.

## Build and install

Clone or download the repository, open Terminal in its folder, and run:

```bash
chmod +x ./scripts/install-macos.sh
./scripts/install-macos.sh
```

The script builds the shared Rust agent and SwiftUI front end, creates `~/Applications/Wooting Switch.app`, and opens the app.

## First use

1. Choose the profile this Mac should use.
2. Select **Remember & activate**.
3. Enable **Open at sign-in** for reconnect and KVM switching.

## Testing help wanted

Windows behavior has been tested with a Wooting 60HE+. macOS compilation and USB/HID behavior should be verified on real Mac hardware. Bug reports should include the Mac model, macOS version, keyboard model, firmware version, and exact error message.
