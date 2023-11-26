[List-of-versions](List-of-versions "wikilink")

  - [Version-3.11](Version-3.11 "wikilink")
  - [Version-3.10](Version-3.10 "wikilink")
  - [Version-3.9](Version-3.9 "wikilink")
  - [Version-3.8](Version-3.8 "wikilink")
  - [Version-3.7](Version-3.7 "wikilink")
  - [Version-3.6](Version-3.6 "wikilink")
  - [Version-3.5](Version-3.5 "wikilink")
  - [Version-3.4](Version-3.4 "wikilink")
  - [Version-3.3](Version-3.3 "wikilink")
  - [Version-3.2](Version-3.2 "wikilink")
  - [Version-3.1](Version-3.1 "wikilink")
  - [Version-3.0](Version-3.0 "wikilink")

## Changes

### Release 3.10.0

Released on *Sunday, July 09, 2006*.

  - The [Disk plugin](Plugin-Disk "wikilink") has been ported to Darwin.
  - The [Battery plugin](Plugin-Battery "wikilink") should work on many Apple computers now.
  - The [Traffic plugin](Plugin-Interface "wikilink") can now ignore certain interfaces. Also, statistics for sent/received packets and errors have been added.
  - A [plugin to monitor APC UPSes](Plugin-APC-UPS "wikilink") using `apcupsd` has been added. Thanks to *Anthony Gialluca* for contributing this plugin and providing me with a test environment :)
  - A [plugin for monitoring an NTP instance](Plugin-NTPd "wikilink") and the local clock drift has been added.

### Release 3.10.1

Released on *Wednesday, July 19, 2006*.

  - A bug in the [APC UPS plugin](Plugin-APC-UPS "wikilink") was fixed: Is the plugin is loaded, but the *apcupsd* cannot be reached, unconnected sockets will pile up and eventually lead to \`Too many open files' errors.

### Release 3.10.2

Released on *Wednesday, November 01, 2006*.

  - The sample config file has been improved.
  - Errors in the [manpages](manpages "wikilink") have been corrected.
  - The [Ping plugin](Plugin-Ping "wikilink") now adds hosts during initialization, not during startup. This speeds up startup when no network connectivity is available. Also, the hosts are being added later when the network is available.
  - Improved BSD-support for the [DF plugin](Plugin-DF "wikilink").
  - Fixed syntax errors in the [Swap plugin](Plugin-Swap "wikilink") for Mac OS X.
  - Fix a wrong structure being passed to `getnameinfo` in the [NTPd plugin](Plugin-NTPd "wikilink").
  - Don't disable the [MySQL plugin](Plugin-MySQL "wikilink") if connecting to the database fails during initialization. Instead, try again in increasing intervals.

### Release 3.10.3

Released on *Saturday, November 04, 2006*.

  - Lubos Stanek has identified a bug in the [NTPd plugin](Plugin-NTPd "wikilink"): When the ntpd's reply was sent in more than one packet, the buffer size was calculated incorrectly, resulting in the reading of uninitialized or freed memory.

### Release 3.10.4

Released on *Thursday, December 21, 2006*.

  - Max Kellermann has identified a bug in the server routine: When opening a socket fails the daemon will (re)try opening the socket in an endless loop, ultimately leading to a `EMFILE` error.
