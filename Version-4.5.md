[List-of-versions](List-of-versions "wikilink")

  - [Version-4.10](Version-4.10 "wikilink")
  - [Version-4.9](Version-4.9 "wikilink")
  - [Version-4.8](Version-4.8 "wikilink")
  - [Version-4.7](Version-4.7 "wikilink")
  - [Version-4.6](Version-4.6 "wikilink")
  - [Version-4.5](Version-4.5 "wikilink")
  - [Version-4.4](Version-4.4 "wikilink")
  - [Version-4.3](Version-4.3 "wikilink")
  - [Version-4.2](Version-4.2 "wikilink")
  - [Version-4.1](Version-4.1 "wikilink")
  - [Version-4.0](Version-4.0 "wikilink")

## Changes

### Release 4.5.0

Released on *Thursday, September 04, 2008*.

  - *collectd:* Added the ability to flush certain identifiers.
  - *collectd:* The concept of \`notification meta data' has been introduced.
  - [FileCount plugin](Plugin-FileCount "wikilink"): The new filecount plugin counts the number of files in a directory and its subdirectories.
  - [IPMI plugin](Plugin-IPMI "wikilink"): Sensor names have been changed to ensure unique names. Notifications upon added and removed sensors can now be generated.
  - [Notify Desktop plugin](Plugin-Notify-Desktop "wikilink"): This new plugin sends notifications to the X desktop using the structure defined in the \`Desktop Notification Specification'.
  - [Notify Email plugin](Plugin-Notify-Email "wikilink"): This new plugin sends out notifications via email, using the `esmtp` library.
  - [OneWire plugin](Plugin-OneWire "wikilink"): The new experimental(\!) onewire plugin reads values, such as temperatures, from sensors connected to the computer via the onewire bus.
  - [Perl plugin](Plugin-Perl "wikilink"): Improved synchronized access to internal data structures and fixed a possible dead-lock.
  - [Perl plugin](Plugin-Perl "wikilink"): Added the ability to flush certain identifiers and marked plugin\_flush\_all() and plugin\_flush\_one() as deprecated in favor of plugin\_flush().
  - [Perl plugin](Plugin-Perl "wikilink"): Added the ability to configure Perl plugins.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): The new postgresql plugin collects statistics about or from a PostgreSQL database.
  - [Processes plugin](Plugin-Processes "wikilink"): The `ProcessMatch` option has been added.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Implement throttling of the \`update queue' to lessen IO load.
  - [TCPConns plugin](Plugin-TCPConns "wikilink"): This plugin has been ported to OpenBSD.
  - [thermal plugin](Plugin-thermal "wikilink"): The new thermal plugin collects system temperatures using Linux ACPI thermal zone data.

### Release 4.5.1

Released on *Thursday, October 16, 2008*.

  - *build system:* Change \`--enable-<plugin>' to abort with an error if dependencies are not met. Thanks to Bruno Prémont for the patch. Also, the poisoning of various string functions has been restricted to debug builds.
  - *collectd:* Fix a memory leak in the global value cache. With every \*missing\* value a couple of bytes would be leaked. Another memory leak in the configuration handling code has been fixed. Thanks to Niraj Tolia for reporting these issues.
  - *collectd:* Fix an off-by-one error in the ignorelist functionality. When using regular expressions, the last character would be missing, possibly matching differently from what one would expect.
  - *collectdmon:* Don't block SIGCHLD. This fixes a potential portability problem.
  - *collectd-nagios:* Fix handling of the \`-d' option. Thanks to Fabian Linzberger for reporting the bug.
  - [IPTables plugin](Plugin-IPTables "wikilink"): Fix an off-by-one error. If a string was just one character too long, it was truncated instead of reporting an error.
  - [Network plugin](Plugin-Network "wikilink"): Fix a memory leak in the configuration handling code. Thanks to Niraj Tolia for reporting this issue.
  - [Perl plugin](Plugin-Perl "wikilink"): Log an error message if bootstrapping `Collectd` fails.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): Don't reopen connection during reinitialization. This fixes a bug under Solaris and potentially other platforms. Missing calls to `PQclear` have been added, too. This fixes memory leaks. Thanks to \``Admin`' for reporting these bugs.
  - [SNMP plugin](Plugin-SNMP "wikilink"): Don't expect null-terminated strings from the Net-SNMP library.
  - [Tail plugin](Plugin-Tail "wikilink"): Call \`clearerr(3)' after reading an EOF. This fixes problems with some `libc`s. Thanks to Matthias Lay for reporting the bug.

### Release 4.5.2

Released on *Friday, January 02, 2009*.

  - *build system:* Check for \`mysql.h' and \`mysql/mysql.h', since the file may be in both locations, especially when the database was installed in a non-standard path. Thanks to Dusty Doris for reporting this.
  - *build system:* Handle the \_POSIX\_PTHREAD\_SEMANTICS defined, needed by Solaris, in the configure script automatically.
  - *build system, tcpconns plugin:* Check for \`kvm\_nlist' and \`kvm\_openfiles' before enabling the plugin: Solaris provides a KVM library with similar functions to the BSD variant, but doesn't provide these necessary functions.
  - *collectd.conf(5):* Various fixes and clarifications.
  - *collectd:* Remove a GNUism (unnamed unions), thus improving portability.
  - *collectd, apcups plugin:* Include "collectd.h" before \<stdlib.h\>. This solves portability problems, especially for Solaris.
  - [DNS plugin](Plugin-DNS "wikilink"): Fix a portability problem with NetBSD.
  - [FileCount plugin](Plugin-FileCount "wikilink"): Fix an off-by-one error. This error may cause a segmentation fault.
  - [Network plugin](Plugin-Network "wikilink"): Fix the handling of `type` in the network protocol. Due to a programming mistake, only 4 or 8 bytes would be copied to a much larger buffer. This caused the `type` to be transferred much more often than necessary. In some cases, e. g. the `cpu` and `cpufreq` plugins being used at the same time, data may be corrupted in those files. Thanks to Bruno Prémont for debugging and reporting this issue.
  - [Processes plugin](Plugin-Processes "wikilink"): Fix a possible segmentation fault when specifying invalid configuration options.
  - [UnixSock plugin](Plugin-UnixSock "wikilink"): Make sure the initialization function is run only once. This resolves a file descriptor leak under systems which run the initialization more than once, such as Solaris.

### Release 4.5.3

Released on *Sunday, February 22, 2009*.

  - *build system:* The check for libupsclient even when \`pkg-config' is not available.
  - *collectd:* Fix error handling in the global cache.
  - Collectd::Unixsock: Error handling has been improved.
  - *ascent plugin:* Fix a memory leak. Thanks to Bruno Prémont for his patch.
  - [IPMI plugin](Plugin-IPMI "wikilink"): Fix an off-by-one error which could cause segmentation faults. Thanks to Peter Holik for his patch.
  - [TCPConns plugin](Plugin-TCPConns "wikilink"): An endianness problem has been fixed in the \*BSD code. Thanks to "thated" for reporting this.

### Release 4.5.4

Released on *Saturday, May 09, 2009*.

  - *Build system, various plugins:* Many build fixes for FreeBSD, OpenBSD, NetBSD, Solaris and Mac OS X. Big thanks to Doug MacEachern for many fixes and providing a build system for many platforms, Ulf Zimmermann for providing a FreeBSD system and Simon Kuhnle for providing an OpenBSD system.
  - *collectd:* Fix a potential race condition when creating directories.
  - [Battery plugin](Plugin-Battery "wikilink"): Don't complain about a missing directory every interval.
  - [DNS plugin](Plugin-DNS "wikilink"): Slight portability fixes.
  - [Exec plugin](Plugin-Exec "wikilink"): Allow executed programs to close STDERR. Thanks to Thorsten von Eicken for reporting this problem.
  - [IRQ plugin](Plugin-IRQ "wikilink"): Fix handling of overflowing 32-bit counters. Thanks to Tomasz Pala for the patch.
  - [Perl plugin](Plugin-Perl "wikilink"): Portability build-fixes. Thanks to Doug MacEachern for the patch.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Fix a possible race condition: If the network plugin is initialized and dispatches a value before the rrdtool plugin is initialized, the daemon may crash.
  - [Memory plugin](Plugin-Memory "wikilink"): Fix a potential problem under Solaris.
