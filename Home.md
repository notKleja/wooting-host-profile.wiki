# Welcome to the Wooting Switch wiki

**Wooting Switch** is a small companion app for people who use the same Wooting keyboard with more than one computer or operating system.

It remembers which onboard keyboard profile belongs to Windows and which belongs to macOS. When the keyboard reconnects, wakes up, or moves through a USB/KVM switch, Wooting Switch restores the profile chosen for that computer.

Your mappings, actuation settings, Rapid Trigger settings, and lighting remain on the keyboard. Continue using **Wootility** to create and edit them. Wooting Switch only selects an existing onboard profile.

## Start here

- **New user:** [[Getting Started]]
- **Windows:** [[Windows Installation]]
- **macOS:** [[macOS Installation]]
- **Daily use:** [[Using Wooting Switch]]
- **Something went wrong:** [[Troubleshooting]]

## Why use it?

A Wooting keyboard can store several onboard profiles, but it does not know that one computer should use P1 and another should use P2. Wooting Switch adds that missing piece without replacing Wootility or storing profile data in the cloud.

Typical examples include Windows gaming plus macOS typing, sharing a keyboard through a KVM, or restoring a preferred profile after sleep and USB reconnect.

## What it does not do

Wooting Switch does not create profiles, remap keys, change firmware, edit RGB, or implement application-based profiles. Those jobs remain in Wootility.

## Safety and coexistence

The app verifies profile changes by reading the keyboard back. It pauses while Wootility is actively editing the device and releases WootDev/RGB ownership after every switch, including error paths.

Avoid enabling both **Wootility App Linking** and **Keep this profile active**. They are two automatic profile switchers and can compete. Wooting Switch detects linked profiles and warns when it finds them.

## More information

- [[How It Works]]
- [[Privacy and Security]]
- [[Protocol and Wootility Compatibility]]
- [[Developer Guide]]

Wooting Switch is an independent community project, not an official Wooting product.
