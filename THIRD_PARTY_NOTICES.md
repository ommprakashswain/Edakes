# Third-party notices

The [Edakes license](LICENSE) covers the original proprietary application. Each third-party component retains its own license and copyright notices.

| Component | Role in Edakes | Upstream and notices |
| --- | --- | --- |
| scrcpy 5.0.1 by Genymobile and contributors | Streams the Android display and carries keyboard and mouse input | [Upstream source](https://github.com/Genymobile/scrcpy/tree/v5.0.1) · [Apache License 2.0](third-party/scrcpy-LICENSE.txt) |
| Android Debug Bridge (ADB) | Authorizes and connects the Windows PC to the Android device | [Android documentation](https://developer.android.com/tools/adb) · [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) |
| Tauri | Hosts the Windows app | [Tauri project and licenses](https://github.com/tauri-apps/tauri#licenses) |
| React | Renders the Edakes interface | [React license](https://github.com/react/react/blob/main/LICENSE) |
| Lucide | Supplies interface icons | [Lucide license](https://github.com/lucide-icons/lucide/blob/main/LICENSE) |
| Figtree | Interface typeface | [Figtree license](https://github.com/google/fonts/blob/main/ofl/figtree/OFL.txt) |

## Modified Android server

The Edakes engine uses a modified scrcpy server for Android 17 virtual-display launching and app handoff between displays. The public engine project documents those changes and its build process.

- [Android 17 virtual-display patch](https://github.com/ommprakashswain/scrcpy-android17-desktop/blob/0e4b3c66da9192cbced51b3ab934b34099926d13/android17-new-display-fix.patch)
- [Engine build with both server patches](https://github.com/ommprakashswain/scrcpy-android17-desktop/blob/0e4b3c66da9192cbced51b3ab934b34099926d13/.github/workflows/build-scrcpy-win64-appsync-experimental.yml)

Edakes is an independent project. Android, Windows and the apps pictured in screenshots belong to their respective owners.
