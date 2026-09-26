# Windows Installation

## Requirements

- 64-bit Windows 10 or Windows 11.
- A supported Wooting keyboard with onboard profiles.
- Profiles already saved through Wootility.

## Install the release

1. Open the [Releases page](https://github.com/notKleja/wooting-host-profile/releases).
2. Download `Wooting-Switch-Setup-Windows-x64.exe` from the latest release.
3. Run the installer.

The installer copies the app to `%LOCALAPPDATA%\WootingHostProfile`, adds **Wooting Switch** to the Start menu, and opens it.

## Unsigned-app warning

The community build is not code-signed. Windows may display an Unknown Publisher or SmartScreen warning. Verify that the ZIP came from this repository's Releases page and compare the published checksum.

## Portable use

Download `Wooting-Switch-Windows-x64-portable.zip`, extract it, and run `WootingHostProfile.WinUI.exe`.

## Updating

Download the newer release and run its installer again. It stops the old app, replaces program files, and preserves settings.

## Removing the app

1. Exit Wooting Switch from its tray menu.
2. Disable **Open at sign-in**.
3. Delete `%LOCALAPPDATA%\WootingHostProfile`.
4. Delete the Start-menu shortcut named **Wooting Switch**.

Settings and logs are stored separately under `%APPDATA%\WootingHostProfile`. Delete that folder too only if you do not want to keep them.
