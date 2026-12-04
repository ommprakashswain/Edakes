# Your first Android desktop

Start with a **Windows 11 x64 PC**, an **Android 15 or newer** phone with compatible desktop support and a **USB data cable**. The configuration tested by the project is listed in [device compatibility](compatibility.md).

## First connection over USB

1. On the PC, [download the Windows installer](https://github.com/ommprakashswain/edakes-releases/releases/latest/download/Edakes-Android-Desktop.exe), run it and open Edakes. ADB and the display engine are bundled.
2. On the phone, find **Build number** in Settings and tap it seven times to enable Developer options if needed. Open **Developer options** and turn on **USB debugging**. The menu location varies by phone.
3. Unlock the phone and connect it to the PC. Android shows **Allow USB debugging?** Approve the connection on your phone after checking that the prompt is for the PC you just connected.
4. Start the wired desktop session in Edakes. When the Android dock appears in the Edakes window, open the app drawer. Launch an app and type into it with your PC keyboard.

![The Android app drawer open in an Edakes window on Windows 11](../assets/app-drawer.webp)

## Try app continuity

Open a supported app on your phone and navigate to a recognizable screen. Leave it open and start a desktop session. The app can move onto the desktop with its current screen intact. To return it to the handset, close the **desktop session**. Closing the app’s own window can close the app instead.

## Switch to your phone’s hotspot

1. With the USB connection still authorized, run the wireless setup in Edakes.
2. Turn on the phone’s Wi-Fi hotspot and connect the PC to that hotspot.
3. Disconnect the USB cable and start the wireless session in Edakes. Keep the PC connected to the hotspot while you work.

Phone-to-PC traffic stays on this local connection. After a phone restart, repeat wireless setup over USB if Edakes cannot reconnect. [Connection help](troubleshooting.md)

## Portable download and verification

The [release page](https://github.com/ommprakashswain/edakes-releases/releases/latest) also offers a file named `Edakes-Portable-<version>-win-x64.zip`. Extract the whole archive before launching Edakes. The `.patch` files and `latest.json` are for the updater.

To check the installer, open PowerShell in the download folder and run:

```powershell
Get-FileHash .\Edakes-Android-Desktop.exe -Algorithm SHA256
```

Compare the result with the entry for that filename in **SHA256SUMS.txt** from the same release.

[Back to Edakes](../README.md) · [Android’s ADB documentation](https://developer.android.com/tools/adb)
