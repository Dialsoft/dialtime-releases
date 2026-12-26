# DIALTIME release notes

> BBS Clock Guardian: keeps The Major BBS v10 on the right time zone and time of day
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALTIME\DIALTIME.RLN.

## v1.2.3 (2026-12-26) Settings screen opens

> The settings screen no longer locks up the sysop who opens it

Fixed
- **S** (settings) locked up the channel: the screen never came and no key
  was taken any more. The BBS locks the keyboard until such a screen has
  been sent, and DIALTIME forgot to send it. Every version up to 1.2.2
  has this fault.

Nothing else has changed. Your settings and data stay as they are.

## v1.2.2 (2026-12-24) No more Windows threads

> Time servers are now asked through the BBS's own internet routines

- **No Windows threads any more.** Before, a Windows thread asked the time
  servers. Now DIALTIME uses the BBS's own non-blocking connections (GALTCPIP)
  and name lookup (GALDNS), as section 32.2 of the v10 Developer's Guide asks.
  Each step does what is ready and returns, so callers are never held up.
- **Shutting down is immediate.** It could wait up to 20 seconds for a time
  server before, and then ended the thread by force.
- DIALTIME now needs the BBS modules GALTCPIP and GALDNS (TCP/IP and Domain
  Name Service). They are part of The Major BBS v10. Time servers are looked up
  through the name server set in the BBS, no longer through Windows.
- A time server has to be a name or an IPv4 address. An IPv6 address is shown as
  not supported.
- Settings, data and `DIALTIME.MSG` options have not changed.

## v1.2.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 1.2.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **It notices a running BBS**, waits until you have shut it down, and never replaces files under it. That also holds for a silent installation (`/S`).
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALTIME folder records what Setup did.
- The module itself has not changed.

## v1.1 (2026-12-22) Settings screen fix

> Fixes the settings screen, which could show values in the wrong boxes

Fixed
- The settings screen: the one-digit "Servers to agree" box was too narrow for
  the BBS to accept as a box, so every value after it landed in the wrong place
  and Exit could be out of reach. It is two wide now.

New
- If the settings screen and the module's list of settings ever disagree, the
  screen stays closed, says so, and writes DIALTIME FSD SCREEN OFF to the audit
  trail. Nothing is changed.

Changed
- Settings-screen templates are now marked as such in DIALTIME.MSG (LEVEL99, as
  the v10 Developer's Guide asks), so the CNF text editor can't damage them.
  This changes the option numbering (MSG layout 2): install the MSG that comes
  with this release. Setup.exe does that for you and keeps your own settings.
- Every build now checks the source against the rules of the v10 Server
  Developer's Guide and the GSBL Programmer's Guide that led to these fixes,
  and the stand-in BBS used for testing enforces them too.

## v1.0 (2026-12-21) First release

> Keeps the BBS on the right time zone and time of day: daylight saving time handled live, the BBS's GMT offset corrected within seconds, internet time checks, and optional Windows clock and zone fixes.

New
- Knows the daylight saving time rules of 13 zones (Eastern is the
  default) or a custom zone, and shows the next clock change.
- Checks every few minutes that the BBS clock matches the correct local
  time, that the BBS's GMT offset is right, and that Windows is on the
  right time zone with automatic DST on.
- Fixes the BBS's own GMT offset when daylight saving time starts or
  ends, within seconds and without a restart (the BBS only works it out
  at startup). Also removes or corrects a wrong TZ variable inside the
  BBS. Every change is measured and undone if it does not help.
- Asks internet time servers (NTP) in the background how far the Windows
  clock is off, and warns you. Several servers must agree, so one wrong
  server can't fool it; servers that refuse are left alone for a day.
- Optional (off until you turn them on): set the Windows clock
  automatically, within safe limits, and set the Windows time zone.
- Sysop page with a big clock and one OK/WRONG line per check; F fixes
  anything now after a YES; C checks now; L shows the log.
- Callers' time page, a red warning box for sysops at logon while a
  problem is open, audit trail alerts, and text variables (DIALTZ,
  DIALUTC, DIALUTCOFS, DIALTIME, DIALDSTCHG) for menus.
- Every option on a live settings screen; changes are in effect at once.
