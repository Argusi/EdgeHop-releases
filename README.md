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
