# Changelog

## [Unreleased]

## [0.2.0] - 2026-12-02

### Added
- Type on the phone: while the phone has the mouse, the PC keyboard types on it too, as a real USB keyboard
  (the phone's own keyboard layout applies). Ctrl+Alt+Esc still brings the mouse back; volume and media keys
  stay on the PC. Turn it off in Settings with "Type on the phone while it has the mouse".

## [0.1.0] - 2026-12-02

First release.

- Move the mouse off the edge of your screen and it carries on, on your Samsung phone, over a USB cable.
  Push back off the phone's edge, or press Ctrl+Alt+Esc, to come back.
- Works with USB debugging off: the phone sees a real USB mouse, so Android draws its own pointer.
- Movement, left and right click, middle and side buttons, scroll wheel and dragging.
- The phone can sit left, right, above or below your screen. Push to hop: a light touch on the edge stays on
  the PC (so a dock on that edge still opens), a firmer push hops.
- Measure each phone screen once (folded and unfolded for a foldable) by watching, without USB debugging;
  switch between them with Ctrl+Alt+F.
- Returns to the PC when the phone is unplugged and when Windows locks or sleeps.
- Tray icon shows the connection; settings window; start with Windows; checks for updates once a day.
- Signed installer that also installs the USB driver, and removes it when uninstalled.
