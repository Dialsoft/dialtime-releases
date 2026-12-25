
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

