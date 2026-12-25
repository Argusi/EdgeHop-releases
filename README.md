<p align="center"><img src="docs/icon.png" width="96" alt=""></p>

# EdgeHop

Use your Windows PC's mouse on your Samsung Android phone. Push the pointer off the edge of your screen and it
carries on, on the phone; push it back off the phone's edge to come back. Like Universal Control, over a USB cable.

- **No USB debugging.** The phone sees a real USB mouse and keyboard and draws its own pointer.
- Movement, clicks, the scroll wheel, dragging and typing all work on the phone.
- Put the phone on any side of your screen. A light touch on that edge stays on the PC; a firmer push hops.
- **Optional phone app** (over your Wi-Fi): switches phone screens by itself when you fold, unfold or turn the
  phone, and shares copied text both ways.
- Without the app, measure each phone screen and switch with **Ctrl+Alt+F**.
- **Ctrl+Alt+Esc** always brings the mouse back to the PC.

## Install

1. Download `EdgeHop-x.y.z-win-x64-setup.exe` from [Releases](https://github.com/Argusi/EdgeHop-releases/releases)
   and run it. Windows asks for administrator permission once: the setup also installs the USB driver.
2. Plug the phone in. EdgeHop's tray icon (by the clock) turns green.
3. On the phone, open **Settings**, search for **pointer**, and turn off **Enhance pointer precision**.
4. Double-click the tray icon to open EdgeHop's settings: choose where the phone sits next to your screen, then
   click **Measure a screen…** and follow the steps (about 20 seconds).

## The phone app (optional)

1. On the phone, open [Releases](https://github.com/Argusi/EdgeHop-releases/releases/latest), download
   `EdgeHop-x.y.z-android.apk` and open it. Android asks you to allow installing apps from your browser.
2. Open EdgeHop on the phone with EdgeHop running on the PC, both on the same Wi-Fi. A 6-digit code shows on
   both screens; press **Pair** on both if they match.
3. In the app, allow **Display over other apps** (for Ctrl+C on the phone) and background use.

**Copied text:** what you copy on the PC goes to the phone when the mouse hops over. What you copy on the phone
reaches the PC after Ctrl+C or a right-click Copy there, and when you press Ctrl+V on the PC (a touch copy too).
The app also has **Send to PC** in the share menu and a quick-settings tile. Copies a password manager marks as
private aren't sent.

The app updates itself from these releases (it asks once to be allowed to install apps). The PC must treat your
Wi-Fi as a **Private** network; if Windows switched it to Public, EdgeHop offers to switch it back.

### Without the cable: Wi-Fi mouse (preview)

With the app's *EdgeHop Wi-Fi mouse* turned on, the PC's mouse and keyboard work the phone over Wi-Fi when it
isn't plugged in (plugged in, the cable is used). To turn it on: in the app, **Open accessibility settings**,
then **Installed apps**, **EdgeHop Wi-Fi mouse**, on. If Android says it's a *restricted setting*: open App info
for EdgeHop, tap **⋮**, **Allow restricted settings**, and try again.

Over Wi-Fi the app draws the PC's pointer and acts for it: a click taps, holding the button long-presses,
dragging and the wheel scroll (a quick swipe flings and opens the notifications), right click and Esc go Back, the Windows key goes Home, and typing goes into the
field you're in, in the PC's keyboard layout (accents and AltGr too). Hopping over turns the phone's screen on.
Not yet: dragging items to move them (rearranging icons, say). Over the cable everything works as on a real
mouse and keyboard.

### What the app's permissions are for

| Android asks for | Why |
|---|---|
| **Notifications** | The "Connected to your PC" notification that keeps the link running, and the "update available" notice. |
| **Devices on your local network** (Android 17) | To find the PC on your Wi-Fi and connect to it. |
| **Background use** (battery) | So Android doesn't close the link to save battery. |
| **Display over other apps** | Android lets only the app in front read the clipboard. After Ctrl+C on the phone, or Ctrl+V on the PC, EdgeHop shows an invisible 1-pixel window for a moment so it may read it, then removes it. Nothing is drawn on screen; the on-screen keyboard may close. |
| **Install unknown apps** (asked at the first update) | So the app can install its own updates from this page. It installs only EdgeHop updates, each checked against the checksum GitHub publishes. |
| **Accessibility: EdgeHop Wi-Fi mouse** (only if you turn it on) | To be the phone's mouse and keyboard without the cable: draw the pointer, tap and swipe where you click and scroll, and type into the field you're in (it reads that field's text to edit it). It acts only on what your paired PC sends and sends nothing back. |

**What goes between the phone and the PC:** the phone's screen size and rotation, and copied text, plus
small "still there?" messages. With the Wi-Fi mouse on, also the PC's pointer, clicks, wheel and keys, from
the PC to the phone. Nothing else: no contacts, files, photos or location, and nothing the phone shows goes to
the PC. Over the cable, typing goes to the phone as a USB keyboard, not through the app.

**Where it goes:** only to the PC you paired with, directly over your own network. Pairing compares a 6-digit
code on both screens so no one can slip in between, and everything after that is encrypted (AES-256). The PC
only accepts the app on networks Windows calls Private. Neither app sends anything to the internet except a
daily update check with GitHub. Copies that a password manager marks as private aren't sent, in either
direction.

## Troubleshooting

**The tray icon isn't green / the phone isn't found over USB**
- *Phone found: install the EdgeHop USB driver*: right-click the tray icon, **Install EdgeHop USB driver…**.
- *Phone needs a replug*: unplug the cable and plug it back in.
- *USB mode EdgeHop can't use*: pull down the phone's notification shade, tap the USB notification and choose
  **File transfer**.
- *Can't open it*: close other phone tools that hold the USB connection (Samsung Smart Switch, Android Studio,
  some backup apps), then replug.
- *Still stuck*: unlock the phone, right-click the tray icon, **Reset phone USB…**. It does what a replug does,
  for the phone only.
- Use a data cable: some charging cables carry no data.

**The phone pointer doesn't land where the PC pointer left, or drifts**
- On the phone: **Settings**, search **pointer**, turn off **Enhance pointer precision**.
- Measure that phone screen again (Settings, **Measure a screen…**), or let the phone app switch screens for you.

**The phone app says "Looking for your PC…" and never connects**
1. The phone and PC must be on the same Wi-Fi (not the phone on mobile data, not a guest network).
2. If the tray says *network is Public*, click it and make your home network Private. Windows sometimes
   switches a network to Public by itself.
3. Reinstalling EdgeHop on the PC puts its firewall rule back, if a security tool removed it.
4. Some routers keep devices apart ("AP isolation" or "client isolation"); turn that off for your home network.

**The app keeps disconnecting**
In the app, tap **Allow background use**. On Samsung phones also check **Settings → Battery → Background usage
limits** and make sure EdgeHop isn't a sleeping app.

**Copied text doesn't come over**
- In EdgeHop's Settings on the PC, **Share copied text with the phone** must be on.
- Phone to PC needs **Display over other apps** allowed for EdgeHop (the app shows a button if it isn't).
- A copy made by touch reaches the PC when you press Ctrl+V on the PC, or with **Send to PC** in the share menu
  or the quick-settings tile.
- Passwords copied from a password manager are left out on purpose.

**Google Play Protect asks about EdgeHop when installing or updating**
Apps from outside the Play Store are new to Google, so Play Protect may show *App scan recommended*.
**Scan app** sends the app file to Google to check, then the install carries on; **Don't install app**
cancels it. Either way your phone stays as it was until the install finishes.

**The pairing code doesn't match**
Press **Cancel** on both. Different codes mean the two aren't talking to each other directly, or another PC
answered; make sure only your PC runs EdgeHop and try again.

**Start over with pairing**
In the app, **Forget this PC**; on the PC, Settings → **Forget the paired phone**. Then open the app again.

**Wi-Fi mouse: the pointer doesn't hop onto the phone without the cable**
- In the app, the *Without the cable* section must say the Wi-Fi mouse is on, and the app must be connected.
- On the PC, Settings: **Without the cable, use the phone over Wi-Fi** must be ticked.
- The tray menu says *Phone connected over Wi-Fi (no cable)* when it's ready.

**Something else**
The tray menu's **Open log** shows what EdgeHop did. To report a problem, open an [issue](https://github.com/Argusi/EdgeHop-releases/issues) with the last lines.

## Requirements

- Windows 10 or 11, 64-bit.
- A Samsung phone with a USB data cable. Tested on a Galaxy Z Fold7. Other Android phones need a later
  version of EdgeHop's driver.
- The phone app: Android 10 or later.

## About the USB driver

EdgeHop uses Microsoft's own WinUSB driver, on the phone's spare modem connection, so File Explorer still sees
the phone for file transfer. Uninstalling EdgeHop puts the phone's normal driver back. The tray menu also has
**Restore normal phone driver**.

## Licence

Free to use; see [LICENSE](LICENSE). Copyright (c) 2026 Argusi.
