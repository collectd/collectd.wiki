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

### Release 4.6.0

Released on *Monday, February 16, 2009*.

  - *collectd:* Added the [filter chain](Chains "wikilink") infrastructure, which allows the user to use `matches` and `targets` to control value processing.
  - *collectd:* The new \`-T' command line argument allows more in-depth testing of a configuration. Thanks to Doug MacEachern for the patch.
  - *collectd-nagios:* The Nagios integration command has been updated to use libcollectdclient. The `percentage` aggregation function has been added. Thanks to Fabian Linzberger for the patch.
  - *libcollectdclient:* A library which abstracts communication with the unixsock plugin for clients has been added.
  - [RegEx match](Match-RegEx "wikilink"): Match values by their identifies using regular expressions.
  - [TimeDiff match](Match-TimeDiff "wikilink"): Match for values with an invalid timestamp.
  - [Value match](Match-Value "wikilink"): Select values by their data sources' values.
  - [Notification target](Target-Notification "wikilink"): Create and dispatch a notification.
  - [Replace target](Target-Replace "wikilink"): Replace parts of an identifier using regular expressions.
  - [Set target](Target-Set "wikilink"): Set (overwrite) entire parts of an identifier.
  - [BIND plugin](Plugin-BIND "wikilink"): This new plugin uses the new HTTP/XML interface to BIND statistics, allowing very detailed name server statistics. Thanks to Bruno Prémont for this plugin.
  - [CPU plugin](Plugin-CPU "wikilink"): Report `interrupt` separately when using sysctlbyname(3) (used under \*BSD). Support for sysctl(3), for example for native OpenBSD support, has been added. Thanks to Simon Kuhnle for the patch.
  - [CSV plugin](Plugin-CSV "wikilink"): Make it possible to write values to STDOUT instead of files. This is meant for testing purposes mostly. The output written to STDOUT is compatible with the exec plugin. Thanks to Doug MacEachern for the patch.
  - [cURL plugin](Plugin-cURL "wikilink"): This new plugin can be used to read web pages and parse them using the same mechanism that's used in the tail plugin.
  - [DBI plugin](Plugin-DBI "wikilink"): This new plugin allows you to connect to a variety of relational databases and use SQL to gather custom statistics from it. It is similar to the already existing PostgreSQL plugin but uses libdbi to communicate with the database(s).
  - [Interface plugin](Plugin-Interface "wikilink"): Use the ignorelist framework when selecting / ignoring interfaces. This allows one to use regular expressions to select interfaces, too.
  - [IPMI plugin](Plugin-IPMI "wikilink"): Handle temporary IPMI error conditions more gracefully. Thanks to Bruno Prémont for this patch.
  - [memcached plugin](Plugin-memcached "wikilink"): Add hit-ratio metric. Thanks to Doug MacEachern for the patch.
  - [MySQL plugin](Plugin-MySQL "wikilink"): Allow connecting to a database via the UNIX domain socket, too. Thanks to Mirko Buffoni for the patch.
  - [Network plugin](Plugin-Network "wikilink"): Further performance improvements for the receive code. This hopefully will help very large setups.
  - [OpenVPN plugin](Plugin-OpenVPN "wikilink"): This new plugin collects statistics provided by the OpenVPN daemon. Thanks to Doug MacEachern for the patch.
  - [Oracle plugin](Plugin-Oracle "wikilink"): This new plugin allows you to connect to an Oracle database and use SQL to gather custom statistics from it. It is similar to the already existing PostgreSQL plugin.
  - [Perl plugin](Plugin-Perl "wikilink"): Compatibility fixes for broken versions of Perl 5.10 have been added.
  - [Perl plugin](Plugin-Perl "wikilink"): Export the newly added plugin\_write() to Perl plugins.
  - [Perl plugin](Plugin-Perl "wikilink"): Added support for \`notification meta data'.
  - [Perl plugin](Plugin-Perl "wikilink"): Added support for the \`filter chain' infrastructure by allowing plugins to register `matches` and `targets`.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): The preferred configuration syntax has been updated to be in line with the syntax used by the new dbi and oracle plugins. The compatibility code for the old syntax is present. Support for the new `Result` blocks and the interval parameter has been added.
  - [Processes plugin](Plugin-Processes "wikilink"): Stacksize and virtual memory usage statistics have been added. Portability fixes.
  - [RRDCacheD plugin](Plugin-RRDCacheD "wikilink"): This new plugin uses the (still in development) RRD accelerator daemon, rrdcached. This daemon works very similar to the original rrdtool plugin of collectd, but adds some more nice features.
  - [Swap plugin](Plugin-Swap "wikilink"): Code for OpenBSD (and possibly other \*BSDs) has been added.

### Release 4.6.1

Released on *Sunday, February 22, 2009*.

  - *collectd:* Many documentation fixes.
  - Collectd::Unixsock: Error handling has been improved.
  - [RegEx match](Match-RegEx "wikilink"): Don't link with the PCRE library.
  - [BIND plugin](Plugin-BIND "wikilink"): Various bugs have been fixed. Thanks to Bruno Prémont for finding and fixing most of them.
  - [IPMI plugin](Plugin-IPMI "wikilink"): Fix an off-by-one error which could cause segmentation faults. Thanks to Peter Holik for his patch.

### Release 4.6.2

Released on *Wednesday, March 18, 2009*.

  - *collectd:* Some Solaris utility code has been improved.
  - *filter subsystem:* Allow `Chains` without default targets.
  - *liboping:* A patch to comply with strict aliasing rules has been added.
  - [TimeDiff match](Match-TimeDiff "wikilink"): Fix a typo: The match was registered with a wrong name which prevented this match to be used as documented. Thanks to Bruno Prémont for finding this problem.
  - [BIND plugin](Plugin-BIND "wikilink"): Fix collection of the cached RR sets. The number of RR sets currently in the cache was collected as a counter value, which is nonsense. Thanks to Bruno Prémont for implementing this.
  - [DNS plugin](Plugin-DNS "wikilink"): Don't pass NULL to \`pcap\_open\_live': Some systems, primarily BSDs, don't take it well and crash.
  - [Oracle plugin](Plugin-Oracle "wikilink"): Portability to 64 bit systems has been improved.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): The default configuration has been improved.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Fix a possible race condition: If the network plugin is brought and dispatches a value before the rrdtool plugin is initialized, the daemon may crash.

### Release 4.6.3

Released on *Tuesday, June 02, 2009*.

  - *Build system, various plugins:* Many build fixes for FreeBSD, OpenBSD, NetBSD, Solaris and Mac OS X. Big thanks to Doug MacEachern for many fixes and providing a build system for many platforms, Ulf Zimmermann for providing a FreeBSD system and Simon Kuhnle for providing an OpenBSD system.
  - *collectd:* Two bugs with the threshold checking have been fixed. The first one prevented thresholds to be checked at all, the second one caused wrong behavior with the persistency option. Thanks to Andrés J. Díaz for fixing these problems.
  - *collectd:* Handling of the `Include` configuration option has been fixed.
  - [Battery plugin](Plugin-Battery "wikilink"): Don't complain about a missing directory every interval.
  - [Exec plugin](Plugin-Exec "wikilink"): Allow executed programs to close STDERR. Thanks to Thorsten von Eicken for reporting this problem.
  - [IRQ plugin](Plugin-IRQ "wikilink"): Fix handling of overflowing 32-bit counters. Thanks to Tomasz Pala for the patch.
  - [Perl plugin](Plugin-Perl "wikilink"): Portability build-fixes. Thanks to Doug MacEachern for the patch.
  - [Memory plugin](Plugin-Memory "wikilink"): Fix a potential problem under Solaris.
  - [Swap plugin](Plugin-Swap "wikilink"): A work-around for 32-bit Solaris has been added. Thanks to Doug MacEachern for the patch.

### Release 4.6.4

Released on *Saturday, July 18, 2009*.

  - *collectd:* Okay-notifications have been fixed. Thanks to Andrés J. Díaz for fixing this bug.
  - *collectd:* A programming error has been fixed in the notification code. The bug may result in an assertion failure.
  - [memcached plugin](Plugin-memcached "wikilink"): Portability fix for Solaris. Thanks to Amit Gupta for reporting the bug.

### Release 4.6.5

Released on *Thursday, September 10, 2009*.

  - *collectd:* Remove old values when a cache entry is marked as missing. This way the [`GETVAL` command](Plain-text-protocol "wikilink") of the [UnixSock plugin](Plugin-UnixSock "wikilink") doesn't return old, no longer valid values when this happens. Thanks to *Andrés J.* Díaz for the patch.
  - apache, ascent, bind, curl, nginx plugins: Advise the cURL library to follow redirects. Thanks to *Joey Hess* for reporting this bug.
  - [DF plugin](Plugin-DF "wikilink"): Check the ignorelist before stating the file system, possibly reducing the number of stats considerably. Thanks to *Joey Hess* for reporting this bug.
  - [IPTables plugin](Plugin-IPTables "wikilink"): Support for the new *libiptc* API has been added. Thanks to *Sebastian Harl* for the patch. The build system has been updated to the plugin only includes the shipped header files when it is linked with the shipped library, too.
  - [libvirt plugin](Plugin-virt "wikilink"): Re-connect to libvirtd if connecting fails. Thanks to *Alan Pevec* for the patch.
  - [PowerDNS plugin](Plugin-PowerDNS "wikilink"): Set a timeout when reading data from the datagram socket. Handling of the “LocalSocket” option has been fixed. An incorrectly used “type” has been corrected. Thanks to *Luke Heberling* for his patches.
