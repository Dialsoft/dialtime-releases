# DIALTIME release notes

> BBS Clock Guardian: keeps The Major BBS v10 on the right time zone and time of day
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALTIME\DIALTIME.RLN.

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
