# Using Wooting Switch

## Choose a profile

The profile menu shows only populated onboard slots. Pick one and select the button beside it.

- **Up to date** — already active and remembered.
- **Activate** — remembered for this OS, but not active now.
- **Remember & activate** — save this selection and activate it.

## Automatic switching

With **Switch profiles automatically** enabled, the watcher checks the keyboard after sign-in, wake, reconnect, and USB/KVM host changes. It changes the profile only when needed and verifies the result.

## Keep this profile active

This optional setting periodically restores the remembered profile after a manual change. Do not combine it with Wootility App Linking or another automatic profile switcher.

## Tray and menu behavior

On Windows, closing or minimizing the window keeps the app in the notification area. Left-click its icon to reopen it; right-click for **Open** and **Exit**.

On macOS, the app can remain available through its menu/Dock presence. The icon can be hidden after setup.

## Status messages

- **Keyboard status unavailable** — cached profile names are being shown.
- **Conflict detected** — Wootility has one or more linked profiles.
- **App Linking status unavailable** — Wootility cache could not be read; this does not mean zero linked profiles exist.
- **Paused while Wootility is active** — the watcher is intentionally waiting rather than competing for the device.
