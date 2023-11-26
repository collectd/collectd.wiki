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

**Version 4.8** has been released on *Sunday, September 13<sup>th</sup>*. The newest release of this version is *4.8.3* which was released on *January 14<sup>th</sup>*. Support for this version has ended.

## New features

The following features first appeared in *version 4.8*. This list is imported from the [Roadmap](Roadmap "wikilink") page.

### [cURL-JSON](Plugin-cURL-JSON "wikilink") plugin

The *cURL-JSON* plugin queries JSON data using *cURL* and parses it using *YAJL*, similar to the [cURL](Plugin-cURL "wikilink") and [memcachec](Plugin-memcachec "wikilink") plugins. This can be used to query *CouchDB* instances. The plugin has been written by *Doug MacEachern*.

### [olsrd](Plugin-olsrd "wikilink") plugin

The *olsrd* plugin queries information about meshed networks from the *Optimized Link State Routing daemon* (olsrd).

### Introduce a `DERIVE` data source type

In order to handle counter resets more gracefully, `DERIVE` and `ABSOLUTE` data sources have been added in addition to the already existing data source types. The initial patch was written by *Mariusz Gronczewski*.

### [TokyoTyrant](Plugin-TokyoTyrant "wikilink") plugin

Plugin to use [TokyoTyrant](http://tokyocabinet.sourceforge.net/tyrantdoc/) to collect information about a [Tokyo Cabinet](http://tokyocabinet.sourceforge.net/) database. The plugin was written by *Paul Sadauskas*.

  -
    *See also:* [Paul's Git repository](http://github.com/absperf/collectd/commits/tokyotyrant)

### [Empty Counter](Match-Empty-Counter "wikilink") match

This simple match can be used to match counters with a counter reading of zero. The intention is to be able to discard inactive counters.

### Meta data

[Meta data](Meta-Data-Interface "wikilink") has been added to the [`value-list-t`](value-list-t "wikilink") structure in [src/plugin.h](https://github.com/collectd/collectd/blob/main/src/plugin.h) and the [`cache-entry-t`](cache-entry-t "wikilink") structure in [src/utils\_cache.c](https://github.com/collectd/collectd/blob/main/src/utils_cache.c). This allows to attach meta data to a specific value list as it is passed around the daemon as well as attaching data to the identifier using the [global-cache](global-cache "wikilink").

### [MadWifi](Plugin-MadWifi "wikilink") plugin

*Ondrej Zajicek* writes:

  -
    *“I am developing a Collectd plugin for Madwifi (a driver for Atheros wifi cards). Madwifi driver allows to run wireless cards in AP mode and have several private ioctls to acquire statistics about stations assciated to that AP, so standard wireless plugin is completely inadequate in that case.”*

The plugin has been commited to [the `master` branch](https://github.com/collectd/collectd/tree/master) on August 11<sup>th</sup>.

### [GenericJMX](Plugin-GenericJMX "wikilink") plugin

A [Java-based](Plugin-Java "wikilink") plugin to read values from the *Java Management Extensions* (JMX). JMX is a generic framework to provide and query various management information. The interface is used by Java processes to provide internal statistics as well as by the *Java Virtual Machine* (JVM) to provide information about the memory used, threads and so on. The configuration is demonstrated in the [contrib/GenericJMX.conf](https://github.com/collectd/collectd/blob/main/contrib/GenericJMX.conf) file. Written by [octo](https://github.com/octo/), tested (also) by [Matthew Sporleder](http://mspo.com).

### [RRDtool plugin](Plugin-RRDtool "wikilink"): Random timeouts

Adding random delays when writing values to RRD files helps to avoid sudden load peaks which appear when all data times out at the same time. Written and tested by *Mariusz Gronczewski*.

### [Write HTTP plugin](Plugin-Write-HTTP "wikilink")

Plugin to send data via HTTP POST requests to a web-server / CGI-script. Written by *Paul Sadauskas*.

### [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink")

This new plugin queries ZFS' *Adaptive Replacement Cache* (ARC). The patch was provided by *Anthony Dewhurst* (*Dagger* in IRC) on August 1<sup>st</sup>. It was merged to *master* on August 30<sup>th</sup>.

## Changes

### Release 4.8.0

Released on *Sunday, September 13, 2009*.

  - *collectd:* Two new [data-source](data-source "wikilink") types, `DERIVE` and `ABSOLUTE`, have been added. `DERIVE` can be used for counters that are reset occasionally. Thanks to *Mariusz Gronczewski* for implementing this.
  - *thresholds:* The advanced threshold options “Percentage”, “Hits”, and “Hysteresis” have been added. Thanks to *Andrés J. Díaz* for hit patches.
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): The new cURL-JSON plugin reads JSON files using the cURL library and parses the contents according to user specification. Among other things, this allows to read statistics from a *CouchDB* instance. Thanks to *Doug MacEachern* for the patch.
  - [DF plugin](Plugin-DF "wikilink"): Using the new “ReportByDevice” option the device rather than the mount point can be used to identify partitions. Thanks to *Paul Sadauskas* for the patch.
  - [DNS plugin](Plugin-DNS "wikilink"): The possibility to ignore numeric QTypes has been added. Thanks to *Mirko Buffoni* for the patch.
  - [GenericJMX plugin](Plugin-GenericJMX "wikilink"): The new, Java-based GenericJMX plugin allows to query arbitrary data from a Java process using the *Java Management Extensions* (JMX).
  - [MadWifi plugin](Plugin-MadWifi "wikilink"): The new MadWifi plugin collects information about Atheros wireless LAN chipsets from the MadWifi driver. Thanks to *Ondrej Zajicek* for his patches.
  - [Network plugin](Plugin-Network "wikilink"): The receive- and send-buffer-sizes have been made configurable, allowing for bigger and smaller packets. Thanks to *Aman Gupta* for the patch.
  - [olsrd plugin](Plugin-olsrd "wikilink"): The new OLSR plugin queries routing information from the *Optimized Link State Routing* daemon.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): A new configuration option allows to define a random write delay when writing RRD files. This spreads the load created by writing RRD files more evenly. Thanks to *Mariusz Gronczewski* for the patch.
  - [Swap plugin](Plugin-Swap "wikilink"): The possibility to collect swapped in/out pages has been added to the Swap plugin. Thanks to *Stefan Völkel* for the patch.
  - [TokyoTyrant plugin](Plugin-TokyoTyrant "wikilink"): The new TokyoTyrant plugin reads the number of records and file size from a running Tokyo Tyrant server. Thanks to *Paul Sadauskas* for the patch.
  - [UnixSock plugin](Plugin-UnixSock "wikilink"): Add the `GETTHRESHOLD` command. This command can be used to query the thresholds configured for a particular [identifier](identifier "wikilink").
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): The new Write HTTP plugin sends the values collected by collectd to a web-server using HTTP POST requests. Thanks to *Paul Sadauskas* for the patch.
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): The new ZFS ARC plugin collects information about the *Adaptive Replacement Cache* (ARC) of the *Zeta File-System* (ZFS). Thanks to *Anthony Dewhurst* for the patch.
  - [Empty Counter match](Match-Empty-Counter "wikilink"): The new Empty Counter match matches value lists, where at least one data source is of type `COUNTER` and the counter value of all counter data sources is zero.

### Release 4.8.1

Released on *Sunday, October 04, 2009*.

  - *Build system:* Issues when building the [IPTables plugin](Plugin-IPTables "wikilink") have been fixed.
  - [Exec plugin](Plugin-Exec "wikilink"): Clear the signal block mask before calling *exec(2)*.
  - [Perl plugin](Plugin-Perl "wikilink"): Declare the `environ` variable. This solves build issues on some platforms.
  - [Processes plugin](Plugin-Processes "wikilink"): Remove unnecessary call of *realloc(3)*. Thanks to *Andrés J. Díaz* for the patch.
  - [UnixSock plugin](Plugin-UnixSock "wikilink"): Fix a (well hidden) race condition related to file descriptor handling.

### Release 4.8.2

Released on *Friday, December 18, 2009*.

  - *Build system*, [Java plugin](Plugin-Java "wikilink"): Don't use “find -L” to search for Java headers, because it's a GNU extension.
  - *Build system:* Support for parallel builds has been improved. Thanks *Sebastian Harl* and *Stefan Völkel* for looking into this.
  - *collectd:* Print error messages to `STDERR` if no log plugin has been loaded.
  - [GenericJMX plugin](Plugin-GenericJMX "wikilink"): Close and re-open the connection upon I/O-errors.
  - [gmond plugin](Plugin-gmond "wikilink"): Fix typos which caused syntax errors.
  - [Memory plugin](Plugin-Memory "wikilink"): Handling of \>4 Gbyte of memory under Mac OS X has been fixed.
  - [Network plugin](Plugin-Network "wikilink"): The license has been changed to LGPL 2.1.
  - [Oracle plugin](Plugin-Oracle "wikilink"): Reconnect to the database if the connection dies.
  - [RRDCacheD plugin](Plugin-RRDCacheD "wikilink"): Work-around for a bug in RRDtool 1.4rc2 has been added.
  - [SNMP plugin](Plugin-SNMP "wikilink"): Handling of negative values has been fixed. Strings containing control characters are now interpreted as hex-strings.
  - [UnixSock plugin](Plugin-UnixSock "wikilink"): A memory leak in the `LISTVAL` command has been fixed. Thanks to *Ben Knight* for his patch.

### Release 4.8.3

Released on *Thursday, January 14, 2010*.

  - *Documentation:* Some manpage fixes.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Fix a bug with random write timeouts. Due to an incorrect initialization some files may be suspended basically indefinitely. After flushing the files they were written regularly again.
