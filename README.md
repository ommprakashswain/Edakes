# Edakes

**Experience your phone as a desktop on your Windows PC.**

Open an app on your phone. Sit down at your PC and pick up on the same screen, right where you left off. Open a second app beside it. Give one window a little more room. Type with your keyboard. Your phone is running the whole thing.

**[Download for Windows 11 · x64](https://github.com/ommprakashswain/edakes-releases/releases/latest/download/Edakes-Android-Desktop.exe)** · [First-time setup](docs/getting-started.md) · [All downloads](https://github.com/ommprakashswain/edakes-releases/releases/latest)

[![License: Closed source](https://img.shields.io/badge/License-Closed%20source-5143A4)](LICENSE) [![Latest release](https://img.shields.io/github/v/release/ommprakashswain/edakes-releases?display_name=tag&label=Release&color=31576B)](https://github.com/ommprakashswain/edakes-releases/releases/latest)

![ChatGPT, Chrome and Google Play in overlapping Android windows, with the Windows taskbar visible below the Android dock.](assets/desktop.webp)

*Three Android apps running on a Redmi Note 7 Pro, shown inside Edakes on Windows 11.* [Watch the desktop in motion](docs/demo.md)

## What makes it a desktop?

An emulator runs another copy of Android. Screen mirroring repeats what’s on the handset. Edakes uses Android Debug Bridge (ADB) to open your phone’s **built-in desktop** on a separate display. The scrcpy engine streams that display to your PC and sends your keyboard and mouse input back to the phone.

| What you can do | Try it |
| --- | --- |
| **Work in multiple windows** | Open two Android apps side by side. Drag a window by its title bar and resize it to fit your work. |
| **Continue on the same screen** | Leave a supported app open on your phone, then start the desktop. Continue in that app with its place and state intact. Close the desktop session to return to the phone. |
| **Use your PC controls** | Click into an Android app, scroll with your mouse and type with your physical keyboard. |
| **Keep using your phone** | Leave one app on the PC and open a different app on the handset. |
| **Connect over USB or hotspot** | Start with a USB data cable. After wireless setup, connect your PC to the phone’s own hotspot. The desktop session works without internet access. |

| Open your app drawer | Put two apps side by side |
| :---: | :---: |
| [![Android app drawer inside the Edakes desktop](assets/app-drawer.webp)](assets/app-drawer.webp) | [![ChatGPT and Google Play arranged side by side on Windows](assets/side-by-side.webp)](assets/side-by-side.webp) |

## Get started

1. Install Edakes on your Windows PC. Your phone needs no companion app.
2. Enable **USB debugging** on the phone. Connect it with a USB data cable, unlock it, and approve the Android authorization prompt for your PC.
3. Start a wired desktop session in Edakes. Open the app drawer and launch a second app to try the desktop for yourself.

**Tested configuration:** Windows 11 x64, Redmi Note 7 Pro, Android 17. Desktop behavior and app continuity depend on the phone’s Android build and the app. [Setup and wireless instructions](docs/getting-started.md) · [Device compatibility](docs/compatibility.md)

## Downloads and help

- **Portable edition and checksums** — Open the [latest release](https://github.com/ommprakashswain/edakes-releases/releases/latest) for the Windows x64 portable ZIP and `SHA256SUMS.txt`.
- **Connection or window problem?** Start with [troubleshooting](docs/troubleshooting.md) or [report a problem](https://github.com/ommprakashswain/edakes-releases/issues/new?template=problem.yml).
- **Tried another phone?** [Share your device test](https://github.com/ommprakashswain/edakes-releases/issues/new?template=device-test.yml) so others can check their setup before downloading.

Edakes is a closed-source Windows application by **Omm Prakash Swain**. This repository hosts official builds, documentation and support. [Product website](https://edakes.ainot.site/) · [License](LICENSE) · [Third-party notices and engine patches](THIRD_PARTY_NOTICES.md)
