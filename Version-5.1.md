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

**Version 5.1** has been released on *Monday, April 2<sup>nd</sup> 2012*. Support for this version has ended.

## Changes

### Release 5.1.0

Released on *Monday, April 2, 2012*.

  - Build system, [IP-Tables plugin](Plugin-IPTables "wikilink"): The shipped version of *libiptc* has been removed.
  - collectd-nagios: A list of value lists can now be queried using `-n LIST`. Thanks to [Sebastian Harl](https://github.com/tokkee/) for his patches.
  - [BIND plugin](Plugin-BIND "wikilink"): The *ParseTime* option has been added. It allows to use the system time rather than the time reported by BIND.
  - [cURL](Plugin-cURL "wikilink"), [memcachec](Plugin-memcachec "wikilink"), [tail](Plugin-Tail "wikilink") plugins: The *ExcludeRegexp* option has been added. Thanks to *Peter Warasin* for his initial patch.
  - [Ethstat plugin](Plugin-Ethstat "wikilink"): The new "ethstat" plugin reads performance statistics directly from ethernet cards. Thanks to *Cyril Feraudet* for his patch.
  - [GenericJMX plugin](Plugin-GenericJMX "wikilink"): Support for querying MBean "Operations" (in addition to "Attributes") has been added. Thanks to [Pierre-Yves Ritschard](https://github.com/pyr/) for his patch.
  - [IRQ plugin](Plugin-IRQ "wikilink"): The selection / ignore code now uses the default ignorelist infrastructure, providing the standard feature set, e.g. regex matching.
  - [MD plugin](Plugin-MD "wikilink"): The new "md" plugin reports the number of disks in various states in Linux software RAID devices. Thanks to *Michael Hanselmann* for his patch.
  - [Modbus plugin](Plugin-Modbus "wikilink"): Support for signed integer register types has been added.
  - [NFS plugin](Plugin-NFS "wikilink"): Support for Solaris has been added. Thanks to *Cosmin Ioiart* for his patch.
  - [numa plugin](Plugin-numa "wikilink"): The new "numa" plugin reports statistics of the *Non-Uniform Memory Access* (NUMA) subsystem of Linux.
  - [Processes plugin](Plugin-Processes "wikilink"): Various fixes for the FreeBSD implementation. Thanks to *Phil Kulin* for his patch.
  - [RRDCacheD plugin](Plugin-RRDCacheD "wikilink"): Passing [FLUSHes](Plain-text-protocol "wikilink") to the caching daemon has been added.
  - [Sensors plugin](Plugin-Sensors "wikilink"): The initialization code has been improved. Thanks to *Henrique de Moraes Holschuh* for his patch.
  - [Swap plugin](Plugin-Swap "wikilink"): The *ReportByDevice* option has been added.
  - [SysLog plugin](Plugin-SysLog "wikilink"): Support for writing notifications has been added. Thanks to *Fabien Wernli* for his patch.
  - [TCPConns plugin](Plugin-TCPConns "wikilink"): Support for AIX has been added. Thanks to *Manuel Luis Sanmartín Rozada* for his patch.
  - [Threshold plugin](Notifications-and-thresholds "wikilink"): The *PersistOK* option has been added. Thanks to *Aaron Brady* for his patch.
  - [Varnish plugin](Plugin-Varnish "wikilink"): Support for Varnish 3.0 has been added. Thanks to Jérôme Renard for his patches.
  - [Write MongoDB plugin](Plugin-Write-MongoDB "wikilink"): The new "write\_mongodb" plugin writes value lists to *MongoDB*, a shema-less database. Thanks to *Akkarit Sangpetch* and *Chris Lundquist* for their work.
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): The new "write\_graphite" plugin writes value lists to Carbon, the storage layer of the Graphite time-series database. Thanks to *Scott Sanders* and [Pierre-Yves Ritschard](https://github.com/pyr/) for their work.
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): Several new statistics have been added. Thanks to *Aurelien Rougemont* for his patches.
  - [Scale target](Target-Scale "wikilink"): Support for scaling specific [data-sources](data-source "wikilink") only has been added. Thanks to *Gerrie Roos* for his patch.
