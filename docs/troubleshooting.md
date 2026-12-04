# Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Edakes can’t find the phone over USB** | Unlock the phone, turn on USB debugging and reconnect it with a data-capable cable. Try another port or cable. Some phones need their manufacturer’s Windows USB driver. [Android’s driver guide](https://developer.android.com/studio/run/oem-usb) |
| **The PC is waiting for authorization** | Look on the unlocked handset for the USB debugging prompt. Reconnect the cable if the prompt disappeared. Approve only the PC you intended to connect. |
| **USB worked, but wireless won’t connect** | Connect the PC to the phone’s own hotspot. If the phone restarted or wireless setup was interrupted, reconnect over USB, run wireless setup again, and then retry. |
| **The desktop opens but an app stays on the phone** | Open that app from the desktop drawer. Try a second app to narrow the problem to one app or the whole desktop. Record the phone model, Android build and Edakes release tag. |
| **An app reopens at its start screen** | Some apps recreate their screen when Android moves them to another display. Try the same handoff with another app and include both results in a report. |
| **A window won’t resize** | Try another app. Resizing depends on the app and the desktop behavior supplied by the phone’s Android build. See [tested configurations](compatibility.md). |
| **A payment app objects to debugging** | End the desktop session and turn off the debugging setting the payment app identifies. Follow the app’s own guidance. Edakes needs an authorized debugging connection when you return. |

## What happens on the network?

The desktop stream and input travel directly between your phone and PC over USB or the local hotspot. Apps that you open on the phone can still use their normal internet connections. Edakes releases also include files for downloading app updates. Windows manages the WebView2 runtime separately.

## Report a problem

Include the release tag, Windows version, phone model, Android build, connection type and the last step that worked. If a log excerpt helps, review it for device identifiers, network addresses and account details before posting. Edakes Windows logs are stored in `%LOCALAPPDATA%\Edakes\logs`.

[Report a problem](https://github.com/ommprakashswain/edakes-releases/issues/new?template=problem.yml) · [Back to Edakes](../README.md)
