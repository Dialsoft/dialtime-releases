# DIALTIME downloads

BBS Clock Guardian: keeps the time and time zone of The Major BBS v10 correct

A module for The Major BBS / Worldgroup **v10**, by Marc (Dialsoft) and Claude (Anthropic AI).
It checks the BBS clock, the BBS GMT offset, the Windows time zone and the Windows clock against internet time (SNTP) on a schedule, fixes the BBS side by itself, and shows everything on a sysop status page. Changing the Windows clock or time zone is an opt-in setting, off by default.
Every file it installs is prefixed `DIAL`; the installer works only inside your BBS folder (default `C:\BBSV10`) and comes with an uninstaller.

## Download

**[Get the newest version](https://github.com/Dialsoft/dialtime-releases/releases/latest)**. Each release offers:

- **DIALTIME-vX.Y-Setup.exe**: double-click installer
- **DIALTIME-vX.Y.zip**: the same files to copy by hand
- release notes on the release page

Older versions: [all releases](https://github.com/Dialsoft/dialtime-releases/releases).

- [Release notes, every version](RELEASE_NOTES.md)
- [Install guide](INSTALL.TXT)
- More: [dialsoft.com](https://dialsoft.com/)

![DIALTIME sysop status page](docs/dialtime-status.png)

---

This repo holds downloads only (no source). `dist/<TAG>/` folders become GitHub releases automatically, and `latest.json` (newest version and links) is refreshed after each release for dialsoft.com.
