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

**Version 5.3** has been released on *Tuesday, April 9<sup>th</sup> 2013*. The newest release is *5.3.2* which as been released on *Thursday, February 26<sup>th</sup> 2015*. Support for this version has ended.

## Changes

### Release 5.3.0

Released on *Tuesday, April 9<sup>th</sup> 2013*.

  - *collectd:* The `Include` statements can now be limited to include only matching files in a directory. Thanks to [Sebastian Harl](https://github.com/tokkee/) for his patch.
  - *collectd:* Dispatches / writes are now handled by a thread pool. This improves reliability and throughput for instances configured to act as a "server". Thanks to [Sebastian Harl](https://github.com/tokkee/) and *Dan Fandrich* for reviewing this change and fixing bugs.
  - [Aggregation plugin](Plugin-Aggregation "wikilink"): Selection of value lists is now possible using regular expressions. Parts of the identifier of the resulting metric can now be set via the configuration file.
  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): The `ReportSeconds` option has been implemented.
  - curl\* plugins: Support for POST requests and custom request headers has been added. Thanks to *Dan Fandrich* for his patch.
  - [cURL-XML plugin](Plugin-cURL-XML "wikilink"): Support for XML namespaces has been added. Thanks to *Dan Fandrich* for his patch.
  - [DBI plugin](Plugin-DBI "wikilink"): Support for numeric options has been added. The `Host` option has been added. Thanks to *Daniel Hilst* for his patch.
  - [Disk plugin](Plugin-Disk "wikilink"): Support for systems with \>256 disks has been fixed. Thanks to *Greg Mason* for his patch.
  - [libvirt plugin](Plugin-virt "wikilink"): Support for memory allocation has been added. Thanks to *Johan Wirén* for his patch.
  - [NetApp plugin](Plugin-NetApp "wikilink"): Support for `SnapVault`, `VFiler` and deduplication / compression and quota metrics. Thanks to [Sebastian Harl](https://github.com/tokkee/) for his patches and *teamix GmbH* for sponsoring this work.
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): The reconnection logic has been improved. Thanks to [Sebastian Harl](https://github.com/tokkee/) for his patches.
  - [RRDtool](Plugin-RRDtool "wikilink"), [RRDCacheD](Plugin-RRDCacheD "wikilink") plugins: The `CreateFilesAsync` option has been implemented. When enabled, new RRD files will be created asynchronously, which improved throughput of server instances. Many thanks to Yves Mettier for all his input and code.
  - [Tail CSV plugin](Plugin-Tail-CSV "wikilink"): This new plugins allows to read metrics from CSV files, such as Snort's statistics file. Thanks to *Kris Nielander* for his patch.
  - [Write MongoDB plugin](Plugin-Write-MongoDB "wikilink"): Authentication options have been added.
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): This new plugin allows sending metrics to Riemann, a stream processing and alerting tool. Big thanks to *Pierre-Yves Ritschard* for his work.

### Release 5.3.1

Released on *Saturday, July 13<sup>th</sup> 2013*.

  - *Documentation:* Various fixes.
  - *Configuration:* Fix error handling: Errors in included files were ignored, causing configuration mistakes to go unnoticed.
  - [DNS plugin](Plugin-DNS "wikilink"): Don't abort when PCAP returns an error.
  - [Modbus plugin](Plugin-Modbus "wikilink"): The reconnection strategy was improved, fixing a segfault in the libmodbud library. Thanks to *Stefan Nickl* and *Fabien Wernli* for their patches.
  - [MySQL plugin](Plugin-MySQL "wikilink"): The notification about a newly running MySQL slave thread has been fixed. Thanks to *Joaquín Cuenca Abela* for the patch.
  - [SNMP plugin](Plugin-SNMP "wikilink"): A build issue has been fixed (C99 mixed declaration). The end-of-tree check has been improved by *Pierre-Yves Ritschard*.
  - [Threshold plugin](Notifications-and-thresholds "wikilink"): Handling of the `Interesting` configuration option has been fixed. Thanks to *Björn* for the patch.
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): A memory leak has been fixed. Thanks to *Dave Cottlehuber* for reporting it.

### Release 5.3.2

Released on *Thursday, February 26<sup>th</sup> 2015*.

  - *Build system:* Numerous fixes. Thanks to *Bjørn Nordbø*, *Jim Radford*, *KOMEDA Shinji*, *Lauri Tirkkonen*, *Manuel Luis Sanmartin Rozada*, [Marc Fournier](https://github.com/mfournier/), *Rainer Müller*, *Yoga Ramalingam* and *Yves Mettier*. [#326](https://github.com/collectd/collectd/issues/326), [#373](https://github.com/collectd/collectd/issues/373), [#653](https://github.com/collectd/collectd/issues/653), [#828](https://github.com/collectd/collectd/issues/828)
  - *collectd:* A use-after-free has been fixed in the `parse_value()` function. Thanks to *Matthias Urlichs*.
  - *collectd:* Fix carriage return sign in types\_list Thanks to [Marc Fournier](https://github.com/mfournier/) and *@NsLib*.
  - *collectd:* Fix programming error in [src/configfile.c](https://github.com/collectd/collectd/blob/main/src/configfile.c) Thanks to *Wilfried Goesgens*.
  - *collectd:* An off-by-one error has been fixed in the `strstripnewline()` function. Patch by [Florian Forster](https://github.com/octo/).
  - *collectd:* Use the complain mechanism to report filter chain write failures. Thanks to [Sebastian Harl](https://github.com/tokkee/).
  - *collectd:* Spelling and grammar of error messages have been fixed. Thanks to *Katelyn Perry* and *Tim Laszlo*.
  - *collectdctl:* Fixed buffering issues which caused trouble on AIX and Solaris. Thanks to *Yoga Ramalingam*.
  - *Documentation:* Details and example about multi-instance filterchain targets have been added. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - *Documentation:* The `CollectStatistics` option of the [RRDCacheD plugin](Plugin-RRDCacheD "wikilink") has been documented. Thanks to *Micha Krause*. [#907](https://github.com/collectd/collectd/issues/907)
  - *Documentation:* The [Write Redis plugin](Plugin-Write-Redis "wikilink") has been documented. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - *Documentation:* The synopsis of the [Threshold plugin](Notifications-and-thresholds "wikilink") has been fixed. Thanks to *Fabien Wernli*.
  - *Documentation:* The `GraphiteSeparateInstances` and `GraphiteAlwaysAppendDS` options of the [AMQP plugin](Plugin-AMQP "wikilink") have been documented. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [Aggregation plugin](Plugin-Aggregation "wikilink"): `utils_vl_lookup`: A race when creating user objects has been fixed. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#535](https://github.com/collectd/collectd/issues/535)
  - [CPU plugin](Plugin-CPU "wikilink"): Temperature code for Mac OS X has been removed. Thanks to [Florian Forster](https://github.com/octo/) and [Marc Fournier](https://github.com/mfournier/). [#22](https://github.com/collectd/collectd/issues/22)
  - [CSV plugin](Plugin-CSV "wikilink"): A regression which would lead to the `DataDir` option to be ignored has been fixed. Thanks to *Manuel Luis Sanmartin Rozada*.
  - [cURL](Plugin-cURL "wikilink"), [cURL-JSON](Plugin-cURL-JSON "wikilink"), [cURL-XML](Plugin-cURL-XML "wikilink") and [Write HTTP](Plugin-Write-HTTP "wikilink") plugins: Call `curl_global_init()` in the plugins' `init()` callback. Thanks to *Jeremy Katz*.
  - [cURL](Plugin-cURL "wikilink") and [memcachec](Plugin-memcachec "wikilink") plugins: Fix calculation of gauge, average, minimum and maximum. Previously, they were calculated from the start of the daemon, which is not the documented behavior. Thanks to [Florian Forster](https://github.com/octo/). [#663](https://github.com/collectd/collectd/issues/663)
  - [Exec](Plugin-Exec "wikilink"), [UnixSock](Plugin-UnixSock "wikilink") plugins: Fix parsing of the `time` option of the `PUTNOTIF` command. Thanks to *Adrian Miron*. [#477](https://github.com/collectd/collectd/issues/477)
  - [Java plugin](Plugin-Java "wikilink"): Conversion from Java's time representaion to collectd's representation has been fixed. Thanks to *Manuel Luis Sanmartín Rozada*.
  - [IPMI plugin](Plugin-IPMI "wikilink"): A conflict with the [Java plugin](Plugin-Java "wikilink") over the `SIGUSR2` signal has been fixed. Thanks to *Vincent Bernat*. [#114](https://github.com/collectd/collectd/issues/114)
  - [Java plugin](Plugin-Java "wikilink"): Make sure `cjni_thread_detach()` is called on all paths. Thanks to [Florian Forster](https://github.com/octo/).
  - [LogFile](Plugin-LogFile "wikilink") and [SysLog](Plugin-SysLog "wikilink") plugins: Avoid total silence in case of a misconfiguration. Thanks to [Marc Fournier](https://github.com/mfournier/) and *Wilfried Goesgens*.
  - [memcached plugin](Plugin-memcached "wikilink"): Connecting to a UNIX socket has been fixed. Thanks to *Jim Radford*.
  - [Network plugin](Plugin-Network "wikilink"): Support for recent versions of *gcrypt* has been added. Thanks to *Vincent Bernat*. [#632](https://github.com/collectd/collectd/issues/632)
  - [Network plugin](Plugin-Network "wikilink"): Robustness of the client connecting behavior has been improved. Thanks to [Florian Forster](https://github.com/octo/). [#627](https://github.com/collectd/collectd/issues/627)
  - [Python plugin](Plugin-Python "wikilink"): Don't create empty meta\_data\_t objects. Thanks to [Florian Forster](https://github.com/octo/). [#716](https://github.com/collectd/collectd/issues/716)
  - [Python plugin](Plugin-Python "wikilink"): Fix Py list length check in `cpy_build_meta()`. Thanks to *Yoga Ramalingam*.
  - [Python plugin](Plugin-Python "wikilink"): The `interval` member was fixed to export seconds as a double. Thanks to *Justin Burnham*.
  - [Replace](Target-Replace "wikilink") and [Set](Target-Set "wikilink") targets: Fix error message. Thanks to [Marc Fournier](https://github.com/mfournier/). [#448](https://github.com/collectd/collectd/issues/448)
  - [RRDtool](Plugin-RRDtool "wikilink") and [RRDCacheD](Plugin-RRDCacheD "wikilink") plugins: Honor the `DataDir` config option; this fixes a regression. Thanks to [Florian Forster](https://github.com/octo/). [#380](https://github.com/collectd/collectd/issues/380)
  - [RRDtool](Plugin-RRDtool "wikilink") and [RRDCacheD](Plugin-RRDCacheD "wikilink") plugins: A memory leak when creating RRD files has been fixed. Thanks to *Yves Mettier*. [#661](https://github.com/collectd/collectd/issues/661)
  - [SNMP plugin](Plugin-SNMP "wikilink"): Fix a memory leak. Thanks to [Marc Fournier](https://github.com/mfournier/) and *Pierre-Yves Ritschard*. [#610](https://github.com/collectd/collectd/issues/610), [#804](https://github.com/collectd/collectd/issues/804)
  - [Swap plugin](Plugin-Swap "wikilink"): Fix behavior under *OpenVZ* by making `cached` optional. Thanks to [Florian Forster](https://github.com/octo/). [#733](https://github.com/collectd/collectd/issues/733)
  - [Threshold plugin](Notifications-and-thresholds "wikilink"): Population of the `time` field in notifications has been added. Thanks to *Manuel Luis Sanmartín Rozada*.
  - [libvirt plugin](Plugin-virt "wikilink"): Only gather stats for running domains. Thanks to *Ruben Kerkhof*.
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Escape characters not supported by Graphite. Thanks to *Pierre-Yves Ritschard* and [Marc Fournier](https://github.com/mfournier/).
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): Make callback names context-dependent. Thanks to [Marc Fournier](https://github.com/mfournier/). [#821](https://github.com/collectd/collectd/issues/821)
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): Receive acknowledge message when using TCP. Thanks to *John-John Tedro*.

### Changes to the next 5.3 release

Changes up to `967685af`.

  - *Build system:* A few missing entries were added to the build summary. `version-gen.sh` has been reverted back to use `/bin/sh` rather than bash and was fixed to work properly on MacOSX. Feature detection now also works if configure is run with `CC="gcc -Wall -Werror"`. The JVM detection has been fixed to properly follow symlinks and now defaults to `/usr/lib/jvm`. Thanks to *Ruben Kerkhof* and [Marc Fournier](https://github.com/mfournier/). [#195](https://github.com/collectd/collectd/issues/195), [#1014](https://github.com/collectd/collectd/issues/1014), [#1024](https://github.com/collectd/collectd/issues/1024)
  - *Documentation:* Various fixes.
  - *collectd:* The plugin loading mechanism was made resistant against libltdl versions vulnerable to CVE-2009-3736. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#951](https://github.com/collectd/collectd/issues/951)
  - *collectd:* A copy-paste error in an error message in `meta_data.c` has been corrected. Thanks to *hshopeful*. [#1006](https://github.com/collectd/collectd/issues/1006)
  - *liboconfig*: A small memory leak was corrected. Thanks to *Ruben Kerkhof* and [Marc Fournier](https://github.com/mfournier/). [#1025](https://github.com/collectd/collectd/issues/1025), [#1027](https://github.com/collectd/collectd/issues/1027)
  - [AMQP plugin](Plugin-AMQP "wikilink"): Support for building against librabbitmq-c 0.6.0 was added. Thanks to *Remi Collet*. [#1008](https://github.com/collectd/collectd/issues/1008)
  - [BIND plugin](Plugin-BIND "wikilink"): A copy-paste mistake has been fixed. Thanks to *Thomas Kho*. [#992](https://github.com/collectd/collectd/issues/992)
  - [cURL-XML plugin](Plugin-cURL-XML "wikilink"): A regression introduced by a previous bugfix as well as some small memory leaks were fixed. Thanks to *Fabien Wernli* and [Marc Fournier](https://github.com/mfournier/). [#935](https://github.com/collectd/collectd/issues/935)
  - [PowerDNS plugin](Plugin-PowerDNS "wikilink"): An error preventing a log message from getting printed has been fixed. Thanks to *Ruben Kerkhof*. [#953](https://github.com/collectd/collectd/issues/953)
  - [Processes plugin](Plugin-Processes "wikilink"), [Swap plugin](Plugin-Swap "wikilink"): These plugins have been fixed to work properly inside FreeBSD jails. Thanks to *biancalana*. [#1019](https://github.com/collectd/collectd/issues/1019)
  - [Processes plugin](Plugin-Processes "wikilink"): The plugin was fixed to work properly on Solaris and is now enabled by default on this platform. Thanks to *Jan Andres*. [#919](https://github.com/collectd/collectd/issues/919)
  - [DBI plugin](Plugin-DBI "wikilink"): A warning mentioning the snmp plugin has been corrected. Thanks to *Vincent Bernat*.
  - [Network plugin](Plugin-Network "wikilink"): Setting the `TimeToLive` option has been made more reliable. Thanks to *Tim Laszlo*. [#654](https://github.com/collectd/collectd/issues/654)
  - [OpenVPN plugin](Plugin-OpenVPN "wikilink"): Avoid reporting errors when no client are connected. Thanks to [Florian Forster](https://github.com/octo/). [#731](https://github.com/collectd/collectd/issues/731)
  - [Notify Email plugin](Plugin-Notify-Email "wikilink"): The plugin isn't linked against libdl at build time anymore. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): Avoid reporting errors about missing values on Solaris 10. Thanks to *Jan Andres*. [#919](https://github.com/collectd/collectd/issues/919)
