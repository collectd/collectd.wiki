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

**Version 4.10** has been released on *Saturday, May 1<sup>st</sup> 2010*. This version is currently supported.

## New features

This is a list of new features in *Version 4.10*, imported from the [Roadmap](Roadmap "wikilink") page.

### [FileCount plugin](Plugin-FileCount "wikilink"): IncludeHidden option

An option to the *FileCount* plugin to include hidden files and directories has been implemented by *Vaclav Malek* (*scippio* on IRC). It has been merged to the *master branch* on *December 25<sup>th</sup>, 2009*.

### [Python plugin](Plugin-Python "wikilink"): Support for Python 3

*Sven* has implemented support for Python 3. The code has been merged to [the `master` branch](https://github.com/collectd/collectd/tree/master) on *January 5<sup>th</sup>, 2010*.

### [cURL-XML plugin](Plugin-cURL-XML "wikilink")

Similar to [cURL-JSON plugin](Plugin-cURL-JSON "wikilink") but with XML as container format. A patch has been sent to the [mailing-list](mailing-list "wikilink") by *Amit Gupta* on *November 16<sup>th</sup>*. After some changes, the plugin has been merged to [the `master` branch](https://github.com/collectd/collectd/tree/master) on *January 13<sup>th</sup>*.

### [Swap plugin](Plugin-Swap "wikilink")

Support for Linux 2.4 ("\<2.6") has been added by *Lorin Scraba*.

### [Apache plugin](Plugin-Apache "wikilink")

Support for the *IdleServers* / *IdleWorkers* value has been added. Thanks to *Gary* (bug #15).

### [Write HTTP plugin](Plugin-Write-HTTP "wikilink")

The *StoreRates* option has been added by *Paul Sadauskas*.

### [cURL](Plugin-cURL "wikilink"), [memcachec](Plugin-memcachec "wikilink"), and [Tail](Plugin-Tail "wikilink") plugins

The `ExcludeRegex` option has been implemented in the matching infrastructure and added to the above plugins. Initial code by *Peter Warasin*.

### [Modbus plugin](Plugin-Modbus "wikilink")

Plugin for reading values from *Modbus* enabled devices via Modbus/TCP. [octo](https://github.com/octo/) is working on it. The code lives in [the `ff/modbus` branch](https://github.com/collectd/collectd/tree/ff/modbus).

### [RegEx match](Match-RegEx "wikilink")

The `Invert` option has been added by *Schmurfy*.

### [Network plugin](Plugin-Network "wikilink")

*Max Henkel* has written patches to select the interface to use manually. (Updated) Patches have been sent to the mailing list on April 2nd.

### Integrate [Pinba plugin](Plugin-Pinba "wikilink")

*Kayo Ayanami* has written a plugin for *collectd* which receives UDP traffic from [Pinba](http://pinba.org/), a profiling extension for PHP. The [collectd-pinba](http://sourceforge.net/projects/collectd-pinba/) plugin is currently available from *sourceforge.net*. Kayo has expressed willingness to re-license his code to a GPLv2-compatible license (currently it's GPLv3 or later) so we can integrate the plugin into the main *collectd* package. Last contact on *January 22<sup>nd</sup>, 2010*.

  -
    Asked for a status update on *April 5<sup>th</sup>, 2010* via email. —[octo](https://github.com/octo/) 13:24, 5 April 2010 (UTC)

## Changes

### Release 4.10.0

Released on *Saturday, May 01, 2010*.

  - *collectd:* JSON output now includes the "dstypes" and "dsnames" fields. This makes it easier for external applications to interpret the data. Thanks to *Chris Buben* for his work.
  - *collectd:* The new "Timeout" option can be used to specify a "timeout" for missing values. This is used in the threshold checking code to detect missing values. Thanks to *Andrés J. Díaz* for the patch.
  - [Apache plugin](Plugin-Apache "wikilink"): Support for "IdleWorkers" (Apache 1.\*: "IdleServers") has been added.
  - [cURL plugin](Plugin-cURL "wikilink"): The new "ExcludeRegex" allows to easily exclude certain lines from the match.
  - [cURL-XML plugin](Plugin-cURL-XML "wikilink"): This new plugin allows to read XML files using cURL and extract metrics included in the files. Thanks to *Amit Gupta* for his work.
  - [FileCount plugin](Plugin-FileCount "wikilink"): The new "IncludeHidden" option allows to include "hidden" files and directories in the statistics. Thanks to *Vaclav Malek* for the patch.
  - [LogFile plugin](Plugin-LogFile "wikilink"): The new "PrintSeverity" option allows to include the severity of a message in the output. Thanks to *Clément Stenac* for his patch.
  - [memcachec plugin](Plugin-memcachec "wikilink"): The new "ExcludeRegex" allows to easily exclude certain lines from the match.
  - [Modbus plugin](Plugin-Modbus "wikilink"): This new plugin allows to read registers from Modbus-TCP enabled devices.
  - [Network plugin](Plugin-Network "wikilink"): The new "Interface" option allows to set the interface to be used for multicast and, if supported, unicast traffic. Thanks to *Max Henkel* for his work.
  - [OpenVPN plugin](Plugin-OpenVPN "wikilink"): The "CollectUserCount" and "CollectIndividualUsers" options allow more detailed control over how to report sessions of multiple users. Thanks to *Fabian Schuh* for his work.
  - [Pinba plugin](Plugin-Pinba "wikilink"): This new plugin receives timing information from the Pinba PHP extension, which can be used for profiling PHP code and webserver performance. Thanks to *Phoenix Kayo* for his work.
  - [Ping plugin](Plugin-Ping "wikilink"): The new "MaxMissed" allows to re-resolve a hosts address when it doesn't reply to a number of ping requests. Thanks to *Stefan Völkel* for the patch.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): The "Interval" config option has been added. The plugin has been relicensed under the 2-clause BSD license. Thanks to *Sebastian Harl* for his work.
  - [Processes plugin](Plugin-Processes "wikilink"): Support for "code" and "data" virtual memory sizes has been added. Thanks to *Clément Stenac* for his patch.
  - [Python plugin](Plugin-Python "wikilink"): Support for Python 3 has been implemented. Thanks to *Sven Trenkel* for his work.
  - [RouterOS plugin](Plugin-RouterOS "wikilink"): Support for collecting CPU load, memory usage, used and free disk space, sectors written and number of bad blocks from MikroTik devices has been added.
  - [Swap plugin](Plugin-Swap "wikilink"): Support for Linux \< 2.6 has been added. Thanks to *Lorin Scraba* for his patch.
  - [Tail plugin](Plugin-Tail "wikilink"): The new "ExcludeRegex" allows to easily exclude certain lines from the match. Thanks to *Peter Warasin* for his patch.
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): The "StoreRates" option has been added. Thanks to *Paul Sadauskas* for his patch.
  - [RegEx match](Match-RegEx "wikilink"): The "Invert" option has been added. Thanks to *Julien Ammous* for his patch.

### Release 4.10.1

Released on *Friday, July 09, 2010*.

  - *Build system:* Checking for *strtok\_r(3)* under Solaris has been fixed.
  - *Portability:* Fixes for Solaris 8 have been applied. Thanks to *Alexander Wuerstlein* for his patch.
  - *collectd:* The shutdown speed when terminating the read threads has been improved.
  - *libcollectdclient:* A format error in the [PUTVAL](Plain-text-protocol "wikilink") command has been removed. Thanks to *Johan Van den Brande* for fixing this.
  - [DF plugin](Plugin-DF "wikilink"): An error message shown when `cu_mount_getlist` fails has been added.
  - [Processes plugin](Plugin-Processes "wikilink"): Missing initialization code for IO members of a struct has been added. Thanks to *Aurélien Reynaud* for fixing this.
  - [Python plugin](Plugin-Python "wikilink"): Memory leaks in the write and notification callbacks have been fixed. A possible crash when the plugin was loaded but not configured has been fixed. Thanks to *Sven Trenkel* for his patches.
  - [SNMP plugin](Plugin-SNMP "wikilink"): Verbosity with regard to unknown ASN types has been increased. A build problem on PowerPC and ARM processors has been fixed by *Aurélien Reynaud*; thanks\!
  - [PowerDNS plugin](Plugin-PowerDNS "wikilink"): Compatibility changes for PowerDNS 2.9.22 and above have been applied. Thanks to *Luke Heberling* for his changes.

### Release 4.10.2

Released on *Saturday, November 27, 2010*.

  - *Documentation:* Various documentation fixes.
  - *collectd:* If including one configuration file fails, continue with the rest of the configuration if possible.
  - *collectd:* Fix a bug in the read function scheduling. In rare cases read functions may not have been called as often as requested.
  - *collectd:* Concurrency issues with `errno(3)` under *AIX* have been fixed: A thread-safe version of errno has to be requested under AIX. Thanks to *Aurélien Reynaud* for his patch.
  - *collectd:* A left-over hard-coded 2 has been replaced by the configurable timeout value.
  - [cURL](Plugin-cURL "wikilink"), [memcachec](Plugin-memcachec "wikilink"), [Tail](Plugin-Tail "wikilink") plugins: Fix handling of `DERIVE` [data-sources](data-source "wikilink"). Matching the end of a string has been improved; thanks to [Sebastian Harl](https://github.com/tokkee/) for the patch.
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): Fix a problem when parsing 64bit integers. Reading JSON data from non-HTTP sources has been fixed.
  - [NetApp plugin](Plugin-NetApp "wikilink"): Pass the interval setting to the dispatch function. Restore compatibility to *NetApp* Release 7.3. Thanks to *Sven Trenkel* for the patch.
  - [Network plugin](Plugin-Network "wikilink"): Be less verbose about unchecked signatures, in order to prevent spamming the logs.
  - [Notify Email plugin](Plugin-Notify-Email "wikilink"): Concurrency problems have been fixed.
  - [Python plugin](Plugin-Python "wikilink"): Set `sys.argv`, since many scripts don't expect that it may not be set. Thanks to *Sven Trenkel* for the patch.
  - [RRDtool](Plugin-RRDtool "wikilink"), [RRDCacheD](Plugin-RRDCacheD "wikilink") plugins: Fix a too strict assertion when creating [RRD](Plugin-RRDtool "wikilink") files.
  - [Swap plugin](Plugin-Swap "wikilink"): A bug which lead to incorrect I/O values has been fixed.
  - [Value match](Match-Value "wikilink"): A minor memory leak has been fixed. Thanks to *Sven Trenkel* for the patch.
