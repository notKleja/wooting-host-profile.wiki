# Troubleshooting

## No profiles appear

1. Confirm the keyboard is connected through a working USB path.
2. Open Wootility and make sure profiles are saved **onboard**.
3. Close Wootility, reopen Wooting Switch, and try again.
4. Reconnect the keyboard.

## The wrong profile keeps returning

Check for another profile switcher. Wootility App Linking and **Keep this profile active** should not both be enabled.

## Keyboard status unavailable

The app is showing cached names because it could not read a verified live state. Reconnect the keyboard and temporarily close Wootility.

## App does not start at sign-in

Enable **Open at sign-in**, then sign out and back in. On Windows, confirm that `Wooting Switch` is allowed in Startup apps.

## Windows blocks the installer

The current release is unsigned. Download only from this repository's Releases page and compare `SHA256SUMS.txt`.

## Logs

Windows: `%APPDATA%\WootingHostProfile\watch.log`

macOS: `~/Library/Application Support/WootingHostProfile/watch.log`

The log rotates at 1 MiB. It records connection and switching events, not keystrokes.

## Reporting a bug

Include the OS version, keyboard model and firmware, Wooting Switch version, Wootility version, exact error text, relevant log lines, and whether a KVM or another USB/profile tool was active. Do not post passwords or unrelated private data.
