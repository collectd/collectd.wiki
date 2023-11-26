[List-of-versions](List-of-versions "wikilink")

  - [Version-5.12](Version-5.12 "wikilink")
  - [Version-5.11](Version-5.11 "wikilink")
  - [Version-5.10](Version-5.10 "wikilink")
  - [Version-5.9](Version-5.9 "wikilink")
  - [Version-5.8](Version-5.8 "wikilink")
  - [Version-5.7](Version-5.7 "wikilink")
  - [Version-5.6](Version-5.6 "wikilink")
  - [Version-5.5](Version-5.5 "wikilink")
  - [Version-5.4](Version-5.4 "wikilink")
  - [Version-5.3](Version-5.3 "wikilink")
  - [Version-5.2](Version-5.2 "wikilink")
  - [Version-5.1](Version-5.1 "wikilink")
  - [Version-5.0](Version-5.0 "wikilink")

**Version 5.2** has been released on *Saturday, November 17<sup>th</sup> 2012*. Support for this version has ended.

## Changes

### Release 5.2.0

Released on *Saturday, November 17<sup>th</sup>, 2012*.

  - *collectd:* The performance of the [`LISTVAL`](Plain-text-protocol "wikilink") command has been improved. Thanks to *Yves Mettier* for the patch.
  - *collectd:* The possibility to configure the collection interval on a per-plugin basis has been added. Huge thanks to *[Sebastian Harl](https://github.com/tokkee/)* for his work.
  - *collectd-tg:* This new binary allows to generate random but real looking collectd network traffic. This can be used to load-test new plugin, for example.
  - *libcollectdclient:* Code for constructing and sending network packets in the binary format has been added.
  - [Aggregation plugin](Plugin-Aggregation "wikilink"): This new plugin allows to aggregate multiple value lists into one.
  - [AMQP](Plugin-AMQP "wikilink") and [Write HTTP](Plugin-Write-HTTP "wikilink") plugins: Meta data is now included in the [JSON](JSON "wikilink") output format. Thanks to *Mark Wong* for the patch.
  - [AMQP plugin](Plugin-AMQP "wikilink"): Support for "Graphite" output has been added. Thanks to *Thomas Meson* for the patch.
  - [ContextSwitch plugin](Plugin-ContextSwitch "wikilink"): Support for AIX has been added. Thanks to *Manuel Rozada* for his patch.
  - [Disk plugin](Plugin-Disk "wikilink"): The "UseBSDName" config option has been added to the Mac OS X version.
  - [GenericJMX plugin](Plugin-GenericJMX "wikilink"): Automatically determine the host name if it isn't configured.
  - [libvirt plugin](Plugin-virt "wikilink"): The "number" interface format has been added. Thanks to *Davide Guerri* for the patch.
  - [memcached plugin](Plugin-memcached "wikilink"): Support for multiple connections has been added. Thanks to *Nicolas Szalay* for the patch.
  - [NTPd plugin](Plugin-NTPd "wikilink"): The "IncludeUnitID" config option has been added. The behavior when a peer is unreachable has been improved. Thanks to *Johan Kiviniemi* for the patches.
  - [Oracle plugin](Plugin-Oracle "wikilink"): The "Host" config option has been added.
  - [PF plugin](Plugin-PF "wikilink"): This new plugin allows to collect statistics from BSD's packet filter "pf". Thanks to *Pierre-Yves Ritschard* and *Stefan Rinkes* for their work.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): The "Instance" config option has been added. Support for writing values to a PostgreSQL database has been added. Thanks to *[Sebastian Harl](https://github.com/tokkee/)* for the patches.
  - [Processes plugin](Plugin-Processes "wikilink"): Support for Solaris has been added. Thanks to *Cosmin Ioiart* for the patch.
  - [Redis plugin](Plugin-Redis "wikilink"): Support for authenticating via password has been added. Thanks to *biancalana* for the patch.
  - [RRDCacheD plugin](Plugin-RRDCacheD "wikilink"): The "HeartBeat", "RRARows", "RRATimespan", "StepSize" and "XFF" config options have been added.
  - [Swap plugin](Plugin-Swap "wikilink"): The "ReportBytes" config option has been added. The AIX version now also exports "reserved" pages and swap-in / swap-out "traffic". Thanks to *Manuel Rozada* for the patch.

### Release 5.2.1

Released on *Sunday, January 27<sup>th</sup>, 2013*.

  - *Build system*: `make distcheck` has been fixed. Build fixes Solaris and systems without gcrypt. Thanks to *Yves Mettier* for his patches.
  - *collectd*: The complaint mechanism was fixed. It reported messages more frequently than intended.
  - [collectd-tg](collectd-tg "wikilink"): A manual page has been added.
  - [DNS plugin](Plugin-DNS "wikilink"): Build issues on FreeBSD have been fixed. Thanks to *Ed Schouten* for his patch.
  - [Ethstat plugin](Plugin-Ethstat "wikilink"): Fix the *Map* config option. An incorrectly used character pointer may lead to a segmentation fault.
  - [Network plugin](Plugin-Network "wikilink"): Build issues on FreeBSD have been fixed. Thanks to *Ed Schouten* for his patch.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): A memory leak in the writing code has been fixed. A use-after-free issue that happened when more than one database was configured was fixed. Thanks to *Sebastian Harl* for fixing these problems.
  - [Redis plugin](Plugin-Redis "wikilink"): A build failure has been fixed. Thanks to *Pierre-Yves Ritschard* for his patch.
  - [Varnish plugin](Plugin-Varnish "wikilink"): Fix a problem with instances without name.
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): A regression which rendered the *SeparateInstances* and *AlwaysAppendDS* options unusable has been fixed. A failed assertion when using types with many data sources has been fixed. Improve reporting of connection errors to not spam log files too much. Thanks to *Pierre-Yves Ritschard* for reporting the logging problem.
