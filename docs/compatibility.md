# Device compatibility

**Edakes desktop mode requires Android 15 or newer and a phone build with compatible desktop support.** The Windows package targets **Windows 11 x64**. The phone supplies the desktop environment, so the Android build, device and individual app all affect the result.

| Phone | Android build | PC | Result |
| --- | --- | --- | --- |
| Redmi Note 7 Pro | Android 17, PixelOS custom ROM | Windows 11 x64 | Project-tested desktop setup. See the [screenshots and recording](demo.md). |

A result applies to the specific combination listed. A Redmi Note 7 Pro running its original MIUI build can behave differently. Other devices and Windows versions are unverified until comparable results are available.

**App continuity.** Apps that preserve their current activity when moved between displays can resume on the same screen. Some apps restart, restrict external displays or limit resizing. Include the app name and the behavior you observed when reporting a test.

**Add your result.** Include the model, Android version and ROM, Windows version, Edakes release tag, connection type and what you could do. Partial success is helpful too. [Submit a device test](https://github.com/ommprakashswain/edakes-releases/issues/new?template=device-test.yml)

[Back to Edakes](../README.md)
