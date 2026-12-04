<h1 align="center">Edakes</h1>

<p align="center"><strong>Experience your phone as a desktop on your Windows PC.</strong></p>

<p align="center">
  <a href="https://github.com/ommprakashswain/edakes-releases/releases/latest/download/Edakes-Android-Desktop.exe"><img src="assets/download-windows.png" alt="Download Edakes for Windows 11 x64" width="440"></a>
</p>

<p align="center"><strong>Desktop mode requires Android 15 or newer.</strong><br>Windows 11 x64 · USB or your phone’s hotspot</p>

<p align="center"><a href="#set-up-edakes-over-usb">USB setup guide</a> · <a href="https://github.com/ommprakashswain/edakes-releases/releases/latest">Portable edition and release notes</a></p>

## How it works

Open an app on your phone and leave it on a page you’ll recognize. Start Edakes on your PC. With a supported app, that same page appears in a desktop window. Click into it, type with your keyboard, then open a second app beside it. Both apps are still running on your phone.

![ChatGPT, Chrome and Google Play running in overlapping Android windows, with the Windows taskbar below the Android dock.](assets/desktop.webp)

*Three Android apps on one Redmi Note 7 Pro, displayed in Edakes on Windows 11.*

1. **Your phone creates the desktop.** After you authorize the connection, Edakes uses Android Debug Bridge (ADB) to start your phone’s built-in desktop on a separate virtual display. Windows doesn’t need to emulate Android.
2. **Your PC shows and controls it.** The bundled scrcpy engine sends the desktop picture to Windows and carries your keyboard and mouse input back to the phone. An ordinary screen mirror shows the handset’s display. This separate display lets you use a different app on the handset while you work.
3. **Your apps can move between screens.** A supported app can bring its current screen to the desktop and return to the phone when you close the **desktop session**. Apps that restart when Android moves them to another display may reopen at their start screen.

![A mouse drags the Dolby Atmos window across another Android app in an Edakes session.](assets/window-demo.gif)

*Drag a window by its title bar to move it. Drag an edge to resize a supported app, or arrange two windows side by side.*

## Set up Edakes over USB

**You’ll need** a Windows 11 x64 PC, an Android 15+ phone with compatible desktop support, and a USB cable that can transfer data. Check your phone’s Android version in **Settings → About phone**. The setup shown here was tested on a **Redmi Note 7 Pro running PixelOS Android 17**. [Device compatibility](docs/compatibility.md)

### 1. Install Edakes on your PC

Use the download button above. Open **`Edakes-Android-Desktop.exe`**, finish the installation, and launch **Edakes**. The Windows installer includes ADB and scrcpy. Your phone needs no companion app.

### 2. Unlock Developer options on your phone

If **Developer options** already appears in Settings, go straight to step 3. Otherwise, find the entry for your phone below and **tap it seven times**. Enter your screen-lock PIN if Android asks. A message confirms that Developer options are enabled.

| Phone software | Where to tap seven times |
| --- | --- |
| Google Pixel or stock-style Android | **Settings → About phone → Build number** |
| Samsung Galaxy | **Settings → About phone → Software information → Build number** |
| Xiaomi HyperOS (for example, Xiaomi 14T) | **Settings → About phone → OS version** |

These are settings paths. Desktop support depends on the phone and its Android build. [Android settings reference](https://developer.android.com/studio/debug/dev-options) · [Xiaomi settings reference](https://www.mi.com/global/support/faq/details/KA-503361/)

### 3. Turn on USB debugging

Return to **Settings** and search for **Developer options**. On Pixel devices, look under **System**. On Xiaomi HyperOS, look under **Additional settings**. Open **Developer options**, scroll to **Debugging**, switch on **USB debugging**, and confirm the prompt.

This gives Edakes a way to ask Android for permission to communicate with this PC. You can leave **Wireless debugging** off for the wired setup.

### 4. Connect the cable and authorize your PC

Unlock your phone, plug the USB data cable into the PC, then start the wired connection in Edakes. Keep the phone screen on and look for **Allow USB debugging?** Tap **Allow** for the PC you just connected. On your own PC, you can select **Always allow from this computer** to remember it.

If you authorized this PC before, Edakes may connect without another prompt. If the phone only charges and Edakes cannot find it, reconnect with a known data cable and try another USB port. [USB troubleshooting](docs/troubleshooting.md)

### 5. Open your first app on the desktop

When the Android dock appears inside the Edakes window, open the **app drawer** and launch an app. Click a text field and type with your PC keyboard. Then launch a second app, grab its title bar and place it alongside the first.

| Open your phone’s app drawer | Work in two windows |
| :---: | :---: |
| [![Android app drawer open in Edakes](assets/app-drawer.webp)](assets/app-drawer.webp) | [![ChatGPT and Google Play side by side](assets/side-by-side.webp)](assets/side-by-side.webp) |

To try the handoff yourself, close the desktop session, open a supported app on the phone, navigate to a specific screen, and start Edakes again. When you finish, close the **Edakes desktop session** to return the app to the handset.

**Prefer wireless?** After the USB connection works, complete wireless setup in Edakes, connect your PC to your phone’s hotspot, and start a wireless session. The desktop connection itself works without internet access. [Wireless setup instructions](docs/getting-started.md#switch-to-your-phones-hotspot)

## Downloads and help

- **Portable edition and checksums** — Open the [latest release](https://github.com/ommprakashswain/edakes-releases/releases/latest) for the Windows x64 portable ZIP and `SHA256SUMS.txt`.
- **Connection or window problem?** Start with [troubleshooting](docs/troubleshooting.md) or [report a problem](https://github.com/ommprakashswain/edakes-releases/issues/new?template=problem.yml).
- **Tried another phone?** [Share your device test](https://github.com/ommprakashswain/edakes-releases/issues/new?template=device-test.yml) so others can check their setup before downloading.

[![License: Closed source](https://img.shields.io/badge/License-Closed%20source-5143A4)](LICENSE) [![Latest release](https://img.shields.io/github/v/release/ommprakashswain/edakes-releases?display_name=tag&label=Release&color=31576B)](https://github.com/ommprakashswain/edakes-releases/releases/latest)

Edakes is a closed-source Windows application by **Omm Prakash Swain**. This repository hosts official builds, documentation and support. [Product website](https://edakes.ainot.site/) · [License](LICENSE) · [Third-party notices and engine patches](THIRD_PARTY_NOTICES.md)
