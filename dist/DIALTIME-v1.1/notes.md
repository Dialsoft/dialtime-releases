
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

