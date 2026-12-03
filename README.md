<p align="center"><img src="docs/icon.png" width="96" alt=""></p>

# EdgeHop

Use your Windows PC's mouse on your Samsung Android phone. Push the pointer off the edge of your screen and it
carries on, on the phone; push it back off the phone's edge to come back. Like Universal Control, over a USB cable.

- **No USB debugging, no app on the phone.** The phone sees a real USB mouse and draws its own pointer.
- Movement, clicks, the scroll wheel and dragging all work on the phone.
- Put the phone on any side of your screen. A light touch on that edge stays on the PC; a firmer push hops.
- Foldables: measure the phone folded and unfolded, and switch with **Ctrl+Alt+F**.
- **Ctrl+Alt+Esc** always brings the mouse back to the PC.

## Install

1. Download `EdgeHop-x.y.z-win-x64-setup.exe` from [Releases](https://github.com/Argusi/EdgeHop-releases/releases)
   and run it. Windows asks for administrator permission once: the setup also installs the USB driver.
2. Plug the phone in. EdgeHop's tray icon (by the clock) turns green.
3. On the phone, open **Settings**, search for **pointer**, and turn off **Enhance pointer precision**.
4. Double-click the tray icon to open EdgeHop's settings: choose where the phone sits next to your screen, then
   click **Measure a screen…** and follow the steps (about 20 seconds).

## Requirements

- Windows 10 or 11, 64-bit.
- A Samsung phone with a USB data cable. Tested on a Galaxy Z Fold7. Other Android phones need a later
  version of EdgeHop's driver.

## About the USB driver

EdgeHop uses Microsoft's own WinUSB driver, on the phone's spare modem connection, so File Explorer still sees
the phone for file transfer. Uninstalling EdgeHop puts the phone's normal driver back. The tray menu also has
**Restore normal phone driver**.

## Licence

Free to use; see [LICENSE](LICENSE). Copyright (c) 2026 Argusi.
