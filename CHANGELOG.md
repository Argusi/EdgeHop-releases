# Changelog

## [Unreleased]

## [0.6.8] - 2026-12-25

### Added
- **Reset phone USB…** in the tray menu: restarts the phone's USB connection when the cable link is stuck, in
  place of unplugging the cable. Windows asks for administrator permission. Only the phone is restarted, not
  other USB devices.

## [0.6.7] - 2026-12-20

### Fixed
- Scrolling with two fingers on a laptop touchpad while the phone had the mouse scrolled the PC instead of
  the phone. Windows sends touchpad scrolling straight to the window under the pointer, past EdgeHop. While
  the phone has the mouse, an invisible EdgeHop window now sits under the hidden PC pointer and passes the
  scrolling on to the phone, up and down and sideways.

## [0.6.6] - 2026-12-20

### Fixed
- Moving the mouse from the phone back to the PC made the app on the phone shrink and grow for a moment and
  play a sound. To hide the phone's pointer, EdgeHop briefly took away the phone's keyboard too, and apps
  redrew themselves for it. EdgeHop now adds a fresh mouse and keyboard before removing the old ones, so the
  pointer still hides but apps see no change.

## [0.6.5] - 2026-12-16

### Fixed
- Folding the phone can lock it while the cover screen stays on, and the PC never heard about it. The phone
  app now checks the lock after every fold or screen change and tells the PC within half a second.

### Changed
- After unlocking, the cable comes back about a second sooner: the phone app looks at the lock four times a
  second instead of once.

## [0.6.4] - 2026-12-16

### Fixed
- The cable could stay off after unlocking the phone: Android sometimes doesn't tell the phone app about an
  unlock, so the PC kept waiting for one. When a screen comes on while the PC thinks the phone is locked, the
  app now checks the lock itself and tells the PC the moment it's unlocked.

## [0.6.3] - 2026-12-16

### Fixed
- The mouse kept jumping back to the PC while working on the phone. EdgeHop's check that it still gets the
  mouse and keyboard went off by mistake and sent the mouse home each time; it now reconnects quietly and the
  phone keeps the mouse. The log says how long input was missed and which program was in front.

### Changed
- Push to hop works both ways: going back to the PC takes the same push as going to the phone, a pause starts
  the push over, and dragging with a button held (selecting text, say) never leaves the phone.

## [0.6.2] - 2026-12-08

### Changed
- Tidier cable retry and phone-lock handling inside EdgeHop (one retry clock, one source for whether the
  phone is locked). One visible effect: after a failed try, the next one now comes on time (1 s, 10 s, ...)
  instead of at the next 5-second check.
- A problem notice (driver missing, USB connection not working) is shown once, and again only after the
  phone has connected or been unplugged, instead of two different repeat rules.
- "Keep the phone awake" pauses while a phone screen is being measured, and a cable failure during measuring
  is handled like any other (the tray shows it and EdgeHop tries again).
- The phone app looks for the PC on port 27920 only (no longer also on 47920, used until 0.5.9).

## [0.6.1] - 2026-12-07

### Fixed
- With the phone app off, pushing toward a locked phone over the cable warned "The phone's USB connection
  isn't working". A phone that refuses the mouse is now taken as locked, without the phone app too: the tray
  says "Phone locked: unlock it to hop", there's no warning, and a push after unlocking connects at once. The
  warning is left for a connection that really is broken (unplug and plug the phone back in).

## [0.6.0] - 2026-12-07

### Fixed
- The cable and a locked phone get along better. The phone app now tells the PC when the phone locks, so
  EdgeHop doesn't hop onto a locked phone over the cable (which broke the connection about a second later):
  the tray says "Phone locked: unlock it to hop", and unlocking makes it ready again at once. If the phone
  locks while it has the mouse, the mouse comes back to the PC. "Keep the phone awake" pauses while it's
  locked. Needs the updated phone app.
- When the cable connection breaks anyway, pushing at the edge tries again at once (at most every 5 s)
  instead of waiting up to a minute, and the warning shows once per outage instead of on every push (with
  RocketDock on the same edge it kept coming back).
- A broken cable connection is no longer reopened nine times in two seconds, which could leave the phone's
  USB "not functioning" until a replug.
- The tray no longer flashes "connected" each time it retries a locked phone: it shows connected only once
  the phone has taken the mouse.
- The phone app link moves to port 27920 (was 47920). With WSL's mirrored networking on, Windows reserves
  Linux's temporary ports, which included 47920, so while WSL ran the app link stayed off: no clipboard sync,
  no Wi-Fi mouse. The setup moves the firewall rule. The updated phone app looks on both ports, so it still
  finds an older EdgeHop; an older phone app finds this EdgeHop only once it has updated itself.
- If the app link's port is taken when EdgeHop starts, EdgeHop tries again every 5 seconds instead of leaving
  the app link off until the next restart.

## [0.5.9] - 2026-12-05

### Added
- Copied images go between the PC and the phone, like copied text: a picture or screenshot copied on the PC is
  on the phone's clipboard when the mouse hops over, and an image copied on the phone (Ctrl+C, or Send to PC)
  lands on the PC's clipboard. With the cable or over Wi-Fi; either way it travels over the phone app's Wi-Fi
  link. Up to 24 MB. When the clipboard holds text as well, the text is sent. Needs the updated phone app.
- With the cable: press and drag sideways on the phone to swipe like a finger (home screen pages, photos,
  tabs). Android doesn't take a mouse drag sideways as a swipe, so the phone app plays it. A press that moves
  up or down, or is held still for a moment first (to select text, say), stays an ordinary mouse press. Needs
  the updated phone app with its Wi-Fi mouse (accessibility service) on.

### Fixed
- Over Wi-Fi, Ctrl+C now copies text selected anywhere on the phone (a web page, a message), not only in a
  text box.
- Over Wi-Fi, a double-click now double-taps (selecting a word, say), even when Wi-Fi delays the clicks.
- A double-click in a text box selects the word, with the cable or over Wi-Fi, also in editors that don't
  take a mouse double-click or played taps as one (Google Keep, Samsung Notes): the phone app long-presses the
  word, as a finger would, so the selection has its handles to drag and the Copy menu.
- Plugging the cable in while controlling the phone over Wi-Fi left the Wi-Fi pointer showing on the phone.
- Copying an image on the phone sent its "content://" address to the PC as text.

## [0.5.8] - 2026-12-04

### Added
- "Keep the phone awake while connected" is now in the tray icon's right-click menu, and is a switch in the
  phone app (shown while connected). It's one setting: changing it in either place changes it everywhere.
  Turned off, the phone's screen can time out at once, also over Wi-Fi.

## [0.5.7] - 2026-12-03

### Fixed
- After a Windows restart, EdgeHop could start without seeing its settings and run on defaults: the phone app
  then didn't recognise the PC and kept looking for it until EdgeHop was restarted. EdgeHop now waits briefly
  for its settings, picks them up if they appear later (the phone reconnects on its own), and never saves
  defaults over them, so the pairing and measured phone screens are kept.

## [0.5.6] - 2026-12-03

### Changed
- Phone app: the ongoing "Connection to the PC" notification no longer puts a badge on the EdgeHop icon.
  Update notices still do.

## [0.5.5] - 2026-12-03

### Changed
- A broken USB connection is no longer announced on its own: it usually means the phone is locked and not in
  use. When you push to the edge to hop and the phone isn't working, EdgeHop tells you then (unlock the phone,
  or unplug it and plug it back in). Problems that need you anyway, like a missing driver, still show at once.

### Fixed
- 0.5.4's slower retries were skipped by EdgeHop's 5-second check, which reopened a broken connection every
  5 seconds; now nothing reopens it before its wait is over.
- After 0.5.4, a replug could be taken for the same broken connection and left "can't open it" for up to a
  minute; a replug now connects at once again.

## [0.5.4] - 2026-12-03

### Fixed
- Locking the phone while EdgeHop was setting up its USB mouse could leave the cable not working until it was
  plugged in again: EdgeHop tried five times in four seconds. It now waits 1 s, then 10 s, 30 s and a minute
  between tries, opens a failing connection once per try instead of nine times, and still connects the moment
  you unlock (when the phone app is connected).
- Plugging the phone in no longer shows "Phone found: install the EdgeHop USB driver" for the split second
  before the driver loads. Phone problems are shown only if they last 3 seconds.

## [0.5.3] - 2026-12-03

### Changed
- The phone app no longer starts by itself when the phone starts up: after a restart it stays quiet until you
  open it. (It still reconnects after updating itself.) If you've turned on the Wi-Fi mouse, Android starts that
  service at start-up as it does every accessibility service; on its own it does nothing.

### Fixed
- When Windows reports the phone's USB connection as not working, EdgeHop no longer tries to open it several
  times a second; it backs off (up to 10 seconds) and still notices a replug at once.
- The log now records each step of starting up, so a start that hangs (one did after the 0.5.2 update) shows
  where.

## [0.5.2] - 2026-12-03

### Fixed
- The phone app said "Starting…" while "Connect to the PC" was off; it now says it's off.
- When setting up the phone's USB mouse failed, EdgeHop retried at once, hundreds of times a second, which left
  the phone's USB connection not working until it was plugged in again. The cause: a locked phone refuses a
  new USB mouse (for example when EdgeHop starts while the phone is locked). EdgeHop now waits a little longer
  after each failure (up to 10 seconds), and the phone app tells it the moment you unlock, so it connects then.
- Wi-Fi mouse: a quick swipe (pressed, moved and let go within about half a second) now works like a finger's:
  it flings lists and opens the notifications and the app drawer, which before slid and sprang back. Slower
  drags still follow the pointer.

### Added
- Wi-Fi mouse: typing uses the PC's keyboard layout, so accents (including accent keys), AltGr characters
  and Caps Lock come out as on the PC. Before, it was the US layout only.
- Wi-Fi mouse: hopping onto the phone turns its screen on, as the cable's mouse does. A locked phone stays
  locked.

### Changed
- Fewer Windows notifications: EdgeHop now notifies only when something needs you (an update, the USB driver,
  a replug, the phone's USB mode, a Public network). Phone and app connecting, disconnecting and switching
  screens no longer notify; the tray icon and its menu show them. The same problem doesn't repeat within a
  minute.

## [0.5.1] - 2026-12-03

### Fixed
- Wi-Fi mouse: the pointer stayed on the phone's screen when the link to the PC dropped (out of Wi-Fi range,
  say). It now goes away as soon as the link ends, and within about 20 seconds if the PC just goes quiet.

### Added
- The phone app's notification has a **Turn off** button: pull down the notifications and tap it to switch the
  app off without opening it. Turn it back on in the app.

### Changed
- Lighter on the phone's battery: without Wi-Fi the app no longer looks for the PC every 15 seconds; it waits
  until Wi-Fi comes back (and then finds the PC at once). The Wi-Fi mouse no longer gets a notice from Android
  each time you switch apps.

## [0.5.0] - 2026-12-03

### Added
- **Wi-Fi mouse (preview): use the phone without the USB cable.** Turn on *EdgeHop Wi-Fi mouse* in the phone's
  accessibility settings (the app has a button for it). When the phone isn't plugged into the PC, the pointer
  still hops onto it at the screen edge, over Wi-Fi: the app draws the PC's pointer and turns clicks into taps
  (held: long press), drags and the wheel into swipes, and typing into text in the field you're in. Right
  click and Esc = Back; the Windows key = Home. Plugged in, the cable is used as before. Turn it off on the PC
  in Settings with "Without the cable, use the phone over Wi-Fi".
- Known limits over Wi-Fi: dragging items to move them (rearranging icons, say) doesn't work, only scrolling;
  typing uses the US keyboard layout; scrolling by dragging moves a little less than the mouse.

## [0.4.1] - 2026-12-02

### Changed
- The phone app is much smaller: about 1.6 MB instead of 23 MB, so it downloads and updates faster.
- The README explains what each of the phone app's permissions is for, what goes between the phone and the
  PC, and how to fix common problems (including Google Play Protect's "App scan recommended" prompt).

## [0.4.0] - 2026-12-02

### Added
- **The EdgeHop phone app** (optional, Android 10 or later), linked to the PC over your Wi-Fi. Pair once with a
  6-digit code shown on both screens; the link is encrypted. Get `EdgeHop-x.y.z-android.apk` from the release
  page; Settings has a link while no phone is paired.
- Automatic phone screens: with the app, EdgeHop knows when you fold, unfold or turn the phone and switches to
  the matching screen by itself, using the phone's exact size. Turn it off in Settings.
- Copied text goes both ways. PC to phone when the mouse hops over; phone to PC after Ctrl+C or a right-click
  Copy on the phone, and when you press Ctrl+V on the PC (so a copy made by touch pastes too). The app also has
  **Send to PC** in the share menu, the text selection menu and a quick-settings tile. Password manager copies
  aren't sent. Turn it off in Settings with "Share copied text with the phone".
- The phone app updates itself from GitHub, like the PC app.
- If Windows treats your Wi-Fi as a Public network (which blocks the phone app), EdgeHop says so and offers to
  switch it to Private.
- The setup adds a Windows Firewall rule for the phone app: port 47920, private networks only, EdgeHop only.

## [0.3.0] - 2026-12-02

### Added
- Arrange the phone beside your screen: in Settings, drag the phone to where it sits and drag its corner to its real size. The pointer crosses only where phone and screen overlap, heights line up as they look, and the phone can hang past the end of the screen. Each phone screen (folded, unfolded) keeps its own place.

- Keep the phone awake: while it's connected and the PC is in use, the phone's screen doesn't time out and lock.
  On by default; turn it off in Settings. When the PC locks or sleeps, the phone times out as usual.
- Sideways scrolling (tilt wheel, two-finger sideways swipe) works on the phone.

### Fixed
- After an update, EdgeHop restarted with administrator rights; it now restarts as you.
- Ctrl+Alt+F while the phone has control switches phone screens (it typed an "f" on the PC).
- Keys no longer stay held on the phone after a UAC prompt or Ctrl+Alt+Del.
- If another program moves the PC pointer while the phone has control, the phone pointer no longer drifts.
- EdgeHop notices if Windows drops its mouse or keyboard hook, returns control to the PC and puts the hook back.
- Lighter on the PC: ordinary mouse movement costs almost nothing; the tray menu opens faster.
- A phone that stops answering is noticed within half a second instead of five.
- A damaged settings file is kept as settings.json.bad instead of being overwritten.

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
