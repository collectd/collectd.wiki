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

**Version 5.4** has been released on *Sunday, August 18<sup>th</sup> 2013*. The newest release is *5.4.3* which as been released on *Tuesday, July 26<sup>th</sup> 2016*. Support for this version has ended.

## Changes

### Release 5.4.0

Released on *Sunday, August 18<sup>th</sup>, 2013*.

  - *collectd*: The `LoadPlugin` config option no longer attempts to load plugins twice. If more than one `LoadPlugin` statement or block is encountered, only the first will have any effect.
  - *collectd*: The `AutoLoadPlugin` option allows to automatically load plugins for which a configuration is found.
  - *collectd*: The `WriteQueueLimitHigh` and `WriteQueueLimitLow` options allow collectd to drop values when under stress, to avoid running out of memory. Thanks to *Yves Mettier* for his patch.
  - [AMQP plugin](Plugin-AMQP "wikilink"): The `GraphiteSeparateInstances` and `GraphiteAlwaysAppendDS` options have been added. Thanks to *Laurent* for the patch.
  - [Aquaero plugin](Plugin-Aquaero "wikilink"): This new plugin reads various metrics, e.g. fan speeds and temperatures, from Aquaero 5, a fan and water cooling control panel. Thanks to *Alex Deymo* for his patch.
  - [cURL plugin](Plugin-cURL "wikilink"): The `MeasureResponseCode` option has been added. Thanks to *Jan Matějka* for his patch.
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): Support for UNIX domain sockets and array wildcards has been added. Thanks to *Jim Radford* for his patch.
  - [cURL-XML plugin](Plugin-cURL-XML "wikilink"): Support for long URLs has been improved.
  - [cgroups plugin](Plugin-cgroups "wikilink"): This new plugin collects CPU accounting information for processes in a cgroup. Thanks to *Michael Stapelberg* for his patch.
  - [DF plugin](Plugin-DF "wikilink"): The `ValuesAbsolute` and `ValuesPercentage` options have been added. Thanks to *Vedran Bartonicek* for the patch.
  - [Exec plugin](Plugin-Exec "wikilink"): Do UID / GID lookups before forking. This should prevent a race condition in the NSS library. Thanks to *Ceri Storey* for the patch.
  - [LVM plugin](Plugin-LVM "wikilink"): This new plugin collects size information from Linux' *Logical Volume Manager* (LVM). Thanks to *Chad Malfait* for his work.
  - [memcached plugin](Plugin-memcached "wikilink"): Support for increment and decrement counts has been added. Thanks to *Blake Matheny* for the patch.
  - [MIC plugin](Plugin-MIC "wikilink"): This new plugin collects CPU and memory usage, power consumption and temperatures of Intel's *Many-Integrated-Core* (MIC) architecture, such as Xeon Phi cards. Thanks to *Evan Felix* for his work.
  - [Netlink plugin](Plugin-Netlink "wikilink"): This plugin has been converted to use the supported `libmnl` library. Thanks to *Andreas Henriksson* for his patch.
  - [nginx plugin](Plugin-nginx "wikilink"): Collection of accepted and handled connections has been added. Thanks to *Patrick Shan* for his patch.
  - [sigrok plugin](Plugin-sigrok "wikilink"): This new plugin collects metrics from *sigrok*, a signal processing framework reading various hardware devices, from light meters to spectrum analyzers. Thanks to *Bert Vermeulen* for his patch.
  - [StatsD plugin](Plugin-StatsD "wikilink"): This new plugin listens to a UDP socket and reads metrics in the StatsD format.
  - [Varnish plugin](Plugin-Varnish "wikilink"): Many additional metrics have been added. Thanks to *Nick Stenning* for his patch.
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Support for `UDP` has been added. Thanks to *Javier Maestro* for his patch.
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): The `TTLFactor` option has been added.

### Release 5.4.2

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
  - *Documentation:* The `GraphiteSeparateInstances` and `GraphiteAlwaysAppendDS` options of the [AMQP plugin](Plugin-AMQP "wikilink") have been documented. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - *Documentation:* Documentation of the `AutoLoadPlugin` option has been improved. Thanks to [Florian Forster](https://github.com/octo/). [#715](https://github.com/collectd/collectd/issues/715)
  - [Aggregation plugin](Plugin-Aggregation "wikilink"): `utils_vl_lookup`: A race when creating user objects has been fixed. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#535](https://github.com/collectd/collectd/issues/535)
  - [CPU plugin](Plugin-CPU "wikilink"): Temperature code for Mac OS X has been removed. Thanks to [Florian Forster](https://github.com/octo/) and [Marc Fournier](https://github.com/mfournier/). [#22](https://github.com/collectd/collectd/issues/22)
  - [cURL](Plugin-cURL "wikilink"), [cURL-JSON](Plugin-cURL-JSON "wikilink"), [cURL-XML](Plugin-cURL-XML "wikilink") and [Write HTTP](Plugin-Write-HTTP "wikilink") plugins: Call `curl_global_init()` in the plugins' `init()` callback. Thanks to *Jeremy Katz*.
  - [cURL](Plugin-cURL "wikilink") and [memcachec](Plugin-memcachec "wikilink") plugins: Fix calculation of gauge, average, minimum and maximum. Previously, they were calculated from the start of the daemon, which is not the documented behavior. Thanks to [Florian Forster](https://github.com/octo/). [#663](https://github.com/collectd/collectd/issues/663)
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): A bug, which triggered when two URLs with a long common prefix were configured, was fixed. Thanks to [Marc Fournier](https://github.com/mfournier/). [#582](https://github.com/collectd/collectd/issues/582)
  - [DBI plugin](Plugin-DBI "wikilink"): Compatibility with new versions of *libdbi* has been restored. Thanks to [Florian Forster](https://github.com/octo/). [#950](https://github.com/collectd/collectd/issues/950)
  - [Exec](Plugin-Exec "wikilink"), [UnixSock](Plugin-UnixSock "wikilink") plugins: Fix parsing of the `time` option of the `PUTNOTIF` command. Thanks to *Adrian Miron*. [#477](https://github.com/collectd/collectd/issues/477)
  - [IPMI plugin](Plugin-IPMI "wikilink"): A conflict with the [Java plugin](Plugin-Java "wikilink") over the `SIGUSR2` signal has been fixed. Thanks to *Vincent Bernat*. [#114](https://github.com/collectd/collectd/issues/114)
  - [Java plugin](Plugin-Java "wikilink"): Conversion from Java's time representation to collectd's representation has been fixed. Thanks to *Manuel Luis Sanmartín Rozada*.
  - [Java plugin](Plugin-Java "wikilink"): Make sure `cjni_thread_detach()` is called on all paths. Thanks to [Florian Forster](https://github.com/octo/).
  - [LogFile](Plugin-LogFile "wikilink") and [SysLog](Plugin-SysLog "wikilink") plugins: Avoid total silence in case of a misconfiguration. Thanks to [Marc Fournier](https://github.com/mfournier/) and *Wilfried Goesgens*.
  - [Network plugin](Plugin-Network "wikilink"): Support for recent versions of *gcrypt* has been added. Thanks to *Vincent Bernat*. [#632](https://github.com/collectd/collectd/issues/632)
  - [Network plugin](Plugin-Network "wikilink"): Robustness of the client connecting behavior has been improved. Thanks to [Florian Forster](https://github.com/octo/). [#627](https://github.com/collectd/collectd/issues/627)
  - [Python plugin](Plugin-Python "wikilink"): Don't create empty `meta_data_t` objects. Thanks to [Florian Forster](https://github.com/octo/). [#716](https://github.com/collectd/collectd/issues/716)
  - [Python plugin](Plugin-Python "wikilink"): Fix Py list length check in `cpy_build_meta()`. Thanks to *Yoga Ramalingam*.
  - [Python plugin](Plugin-Python "wikilink"): The `interval` member was fixed to export seconds as a double. Thanks to *Justin Burnham*.
  - [RRDtool](Plugin-RRDtool "wikilink") and [RRDCacheD](Plugin-RRDCacheD "wikilink") plugins: A memory leak when creating RRD files has been fixed. Thanks to *Yves Mettier*. [#661](https://github.com/collectd/collectd/issues/661)
  - [SNMP plugin](Plugin-SNMP "wikilink"): Fix a memory leak. Thanks to [Marc Fournier](https://github.com/mfournier/) and *Pierre-Yves Ritschard*. [#610](https://github.com/collectd/collectd/issues/610), [#804](https://github.com/collectd/collectd/issues/804)
  - [StatsD plugin](Plugin-StatsD "wikilink"): Support for samplerates in timer metrics was added. Thanks to *John Leach*. [#461](https://github.com/collectd/collectd/issues/461)
  - [Swap plugin](Plugin-Swap "wikilink"): Fix behavior under *OpenVZ* by making `cached` optional. Thanks to [Florian Forster](https://github.com/octo/). [#733](https://github.com/collectd/collectd/issues/733)
  - [Threshold plugin](Notifications-and-thresholds "wikilink"): Population of the `time` field in notifications has been added. Thanks to *Manuel Luis Sanmartín Rozada*.
  - [libvirt plugin](Plugin-virt "wikilink"): Only gather stats for running domains. Thanks to *Ruben Kerkhof*.
  - [LVM plugin](Plugin-LVM "wikilink"): An issue with *Volume Groups* (VGs) without *Logical Volumes* (LVs) has been fixed. Thanks to *Jan Kundrát*.
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Escape characters not supported by Graphite. Thanks to *Pierre-Yves Ritschard* and [Marc Fournier](https://github.com/mfournier/).
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): Make callback names context-dependent. Thanks to [Marc Fournier](https://github.com/mfournier/). [#821](https://github.com/collectd/collectd/issues/821)
  - [Write Redis plugin](Plugin-Write-Redis "wikilink"): A formatting bug, which resulted in totally unusable numbers being transmitted to Redis, was fixed. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): Receive acknowledge message when using TCP. Thanks to *John-John Tedro*.

### Release 5.4.3

Released on *Tuesday, July 26<sup>th</sup> 2016*.

  - *Build system:* A deprecation warning has been removed. Thanks to [Florian Forster](https://github.com/octo/).
  - *Build system:* An ordering issue when build the AMQP plugin was corrected. Thanks to *Shahul Hameed*.
  - *Build system:* Building the gmond plugin against recent libganglia versions has been added. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1129](https://github.com/collectd/collectd/issues/1129)
  - *Build system:* `collectd-tg` now builds on AIX. Thanks to *Manuel Luis Sanmartín Rozada*. [#542](https://github.com/collectd/collectd/issues/542)
  - *Build system:* `version-gen.sh` portablility was improved. Thanks to [Marc Fournier](https://github.com/mfournier/) and *Ruben Kerkhof*.
  - *Build system:* Compiling utils\_dns.c on Solaris has beed fixed. Thanks to *Yves Mettier*, *Dagobert Michelsen* and [Florian Forster](https://github.com/octo/). [#348](https://github.com/collectd/collectd/issues/348)
  - *Build system:* Default JDK detection got improved. Thanks to *Ruben Kerkhof* and [Marc Fournier](https://github.com/mfournier/).
  - *Build system:* Detection and handling of *librrd* 1.6 and later has been fixed. Thanks to *Ruben Kerkhof*.
  - *Build system:* notify\_email build options got corrected to make it build on non-GNU libc systems. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - *Build system:* Protobuf building and logging has been improved. Thanks to *Ruben Kerkhof*.
  - *Build system:* The `make distcheck` target was fixed to properly handle java build artifacts. Thanks to [Florian Forster](https://github.com/octo/).
  - *Build system:* The configure script got fixed to work properly when called with `CC="gcc -Wall -Werror"` . Thanks to [Marc Fournier](https://github.com/mfournier/).
  - *Build system:* The configure script will now fail if pkg-config isn't available. Thanks to *Ruben Kerkhof*.
  - *Build system:* The users plugin now builds properly on Solaris when libstatgrab is available. Thanks to *Dagobert Michelsen*. [#1061](https://github.com/collectd/collectd/issues/1061)
  - *Build system:* Various fixes have been done to improve library detection on FreeBSD. Thanks to *Ruben Kerkhof*.
  - *collectd2html:* Several perl errors have been corrected. Thanks to *Ruud van Melick*. [#1103](https://github.com/collectd/collectd/issues/1103)
  - *collectd:* A global gauge format-string is now used to avoid loss of precision. Thanks to [Florian Forster](https://github.com/octo/). [#1039](https://github.com/collectd/collectd/issues/1039)
  - *collectd:* A race condition at plugin initialization time was fixed. Thanks to *Jan Andres*. [#1316](https://github.com/collectd/collectd/issues/1316)
  - *collectd:* Autoloading now properly sets plugin context, allowing plugins to determine the interval. Thanks to [Florian Forster](https://github.com/octo/). [#1069](https://github.com/collectd/collectd/issues/1069)
  - *collectd:* Empty `Plugin` blocks are now supported by the configuration file parser. Thanks to *Manuel Luis Sanmartín Rozada*. [#1035](https://github.com/collectd/collectd/issues/1035)
  - *collectd:* The address of the *Free Software Foundation* has been fixed in GPL license headers. Thanks to *Ruben Kerkhof*.
  - *collectd:* Writing to a closed TCP socket is now properly handled. Thanks to *Tamás Földesi*. [#1104](https://github.com/collectd/collectd/issues/1104)
  - *Documentation:* iptables plugin: IPv6 configuration option has been added to the collectd.conf(5) manpage. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1496](https://github.com/collectd/collectd/issues/1496)
  - [AMQP plugin](Plugin-AMQP "wikilink"): The plugin was fixed to build against librabbitmq 0.6.0. Thanks to *Remi Collet*. [#1008](https://github.com/collectd/collectd/issues/1008)
  - [Apache plugin](Plugin-Apache "wikilink"): A warning about a possible misconfiguration has been added. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [Apache plugin](Plugin-Apache "wikilink"): The plugin was extended to parse the whole response, required to support Apache versions greater than 2.4.17. Thanks to [Marc Fournier](https://github.com/mfournier/) and [Florian Forster](https://github.com/octo/). [#1170](https://github.com/collectd/collectd/issues/1170), [#1343](https://github.com/collectd/collectd/issues/1343)
  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): Log messages are now prefixed with the plugin name. Thanks to *Sergey*. [#1329](https://github.com/collectd/collectd/issues/1329)
  - [Bind plugin](Plugin-BIND "wikilink"): The type\_instance now gets properly sanitized. Thanks to *Thomas Kho*. [#992](https://github.com/collectd/collectd/issues/992)
  - [CPU plugin](Plugin-CPU "wikilink"): Error messages on MacOSX have been improved. Thanks to [Florian Forster](https://github.com/octo/). [#22](https://github.com/collectd/collectd/issues/22)
  - [cURL plugin](Plugin-cURL "wikilink"): A typo in an error message got corrected. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [cURL](Plugin-cURL "wikilink"), [cURL-JSON](Plugin-cURL-JSON "wikilink") and [cURL-XML](Plugin-cURL-XML "wikilink") plugins: A memory leak when allocating more memory fails has been fixed. Thanks to *Brandon Arp*.
  - [DF plugin](Plugin-DF "wikilink"): An bug preventing filesystems which don't report inodes such as btrfs has been corrected. Thanks to *Marek Becka*. [#1096](https://github.com/collectd/collectd/issues/1096)
  - [DF plugin](Plugin-DF "wikilink"): Duplicate entries are no longer reported twice. Thanks to *Stefan Brüns* and [Florian Forster](https://github.com/octo/). [#1402](https://github.com/collectd/collectd/issues/1402)
  - [DF plugin](Plugin-DF "wikilink"): Legacy code for skipping "rootfs" mount points has been removed. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1402](https://github.com/collectd/collectd/issues/1402)
  - [DF plugin](Plugin-DF "wikilink"): Legacy references to the `ReportReserved` option have been removed. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [DF plugin](Plugin-DF "wikilink"): Reading the mtab now uses a reentrant function when possible. Thanks to *Ruben Kerkhof*. [#1163](https://github.com/collectd/collectd/issues/1163)
  - [Ethstat plugin](Plugin-Ethstat "wikilink"): Code to strip leading whitespace from device names. This works around an issue in the *VMXNet3* driver. Thanks to *Thomas Guthmann*. [#1059](https://github.com/collectd/collectd/issues/1059)
  - [Exec plugin](Plugin-Exec "wikilink"): A file descriptor leak when the plugin is configured to run as a non-existing user was corrected. Thanks to *Gautam BT* and [Marc Fournier](https://github.com/mfournier/). [#762](https://github.com/collectd/collectd/issues/762)
  - [Exec plugin](Plugin-Exec "wikilink"): A problem in the error handling of an *fdopen()* failure has been fixed. Thanks to @ciomaire.
  - [Interface plugin](Plugin-Interface "wikilink"): Documentation about regular expressions in the ignore list has been added. Thanks to *Jakub Jankowski*.
  - [IRQ plugin](Plugin-IRQ "wikilink"): The `FIQ` line is now skipped as it doesn't contain any counter. Thanks to *Ruben Kerkhof*. [#971](https://github.com/collectd/collectd/issues/971)
  - [Modbus plugin](Plugin-Modbus "wikilink"): The debug output has been disabled by default. It is now only enabled when building with `--enable-debug`. Thanks to *Eric Sandeen* and [Marc Fournier](https://github.com/mfournier/).
  - [MongoDB plugin](Plugin-MongoDB "wikilink"): A memory leak has been fixed and some adaptations to the current API of the *mongo-c-driver* have been made. Thanks to [Florian Forster](https://github.com/octo/). [#956](https://github.com/collectd/collectd/issues/956)
  - [Network plugin](Plugin-Network "wikilink"): A check for the initialization of secure memory has been added. Previously, failure to initialize this memory was ignored. Thanks to @yujokang. [#1665](https://github.com/collectd/collectd/issues/1665)
  - [Network plugin](Plugin-Network "wikilink"): A heap overflow has been fixed in the server code. This issue can be triggered remotely and is potentially exploitable. Thanks to *Emilien Gaspar*. CVE-2016-6254
  - [Network plugin](Plugin-Network "wikilink"): The TimeToLive option handling was made more robust. Thanks to *Tim Laszlo*. [#654](https://github.com/collectd/collectd/issues/654)
  - [NTPd plugin](Plugin-NTPd "wikilink"): Documentation about the required "mode 7" has been added. Thanks to *Jakub Jankowski*.
  - [NTPd plugin](Plugin-NTPd "wikilink"): Reporting of `time_offset-loop` was corrected to match the values from ntpq/ntpdc. Thanks to *Pierre Fersing* and [Florian Forster](https://github.com/octo/). [#1300](https://github.com/collectd/collectd/issues/1300)
  - [OpenVPN plugin](Plugin-OpenVPN "wikilink"): The plugin was fixe to avoid signaling an error when no clients were connected. Thanks to [Florian Forster](https://github.com/octo/). [#731](https://github.com/collectd/collectd/issues/731)
  - [Perl plugin](Plugin-Perl "wikilink"): Init callbacks have been changed to run essentially single-threaded to avoid race conditions by init functions which create additional threads. Thanks to *Pavel Rochnyack*. [#1706](https://github.com/collectd/collectd/issues/1706)
  - [PF plugin](Plugin-PF "wikilink") and [DNS plugin](Plugin-DNS "wikilink"): These plugins have been fixed to build properly on OpenBSD again. Thanks to *Ruben Kerkhof*.
  - [Processes plugin](Plugin-Processes "wikilink"): A compilation error on systems without `regex.h` has been fixed. Thanks to *Corey Kosak*.
  - [Processes plugin](Plugin-Processes "wikilink"): A memory leak on Solaris has been fixed. Thanks to *Jim Quinn*.
  - [Processes plugin](Plugin-Processes "wikilink") and [Swap plugin](Plugin-Swap "wikilink"): These plugins have been corrected to also work inside FreeBSD jails. Thanks to *biancalana*. [#1019](https://github.com/collectd/collectd/issues/1019)
  - [Processes plugin](Plugin-Processes "wikilink"): A warning about too long process names has been added. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1284](https://github.com/collectd/collectd/issues/1284)
  - [Processes plugin](Plugin-Processes "wikilink"): Process counting on the FreeBSD and OpenBSD platforms has been fixed. Thanks to *Herve COMMOWICK*. [#1298](https://github.com/collectd/collectd/issues/1298)
  - [Processes plugin](Plugin-Processes "wikilink"): The plugin was fixed to work properly on Solaris. Thanks to *Jan Andres*. [#919](https://github.com/collectd/collectd/issues/919)
  - [Python plugin](Plugin-Python "wikilink"): A double-free bug got fixed. Thanks to *Sven Trenkel*. [#1285](https://github.com/collectd/collectd/issues/1285)
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): A race condition leading to corrupt RRD file creation has been fixed. Thanks to *Manuel Luis Sanmartín Rozada*. [#1031](https://github.com/collectd/collectd/issues/1031)
  - [SNMP plugin](Plugin-SNMP "wikilink"): The `Gauge32` signedness was corrected to match RFC1902. Thanks to *Nathan Ward*. [#1325](https://github.com/collectd/collectd/issues/1325)
  - [StatsD plugin](Plugin-StatsD "wikilink"): A deadlock on plugin shutdown has been fixed. Thanks to *Pavel Rochnyack* [#1703](https://github.com/collectd/collectd/issues/1703)
  - [StatsD plugin](Plugin-StatsD "wikilink"): A memory leak was corrected. Thanks to [Florian Forster](https://github.com/octo/). [#997](https://github.com/collectd/collectd/issues/997)
  - [StatsD plugin](Plugin-StatsD "wikilink"): A symbol lookup error was fixed by properly linking the plugin against libm. Thanks to [Florian Forster](https://github.com/octo/).
  - [StatsD plugin](Plugin-StatsD "wikilink"): `utils_latency`: Support for including values above 1000 in percentile calculation has been added. Thanks to *Yoga Ramalingam*. [#401](https://github.com/collectd/collectd/issues/401)
  - [StatsD plugin](Plugin-StatsD "wikilink"): `utils_latency`: Two division by zero error conditions have been corrected. Thanks to *Wilfried Goesgens*. [#655](https://github.com/collectd/collectd/issues/655)
  - [StatsD plugin](Plugin-StatsD "wikilink"): Counters absolute counts are now also reported. Thanks to *Pierre-Yves Ritschard*. [#1311](https://github.com/collectd/collectd/issues/1311)
  - [StatsD plugin](Plugin-StatsD "wikilink"): The plugin now emits NaN values when no timer event is recorded. Thanks to [Florian Forster](https://github.com/octo/). [#1038](https://github.com/collectd/collectd/issues/1038), [#1039](https://github.com/collectd/collectd/issues/1039)
  - [StatsD plugin](Plugin-StatsD "wikilink"): The plugin was corrected to avoid crashing when negative timer values are submitted. Thanks to [Florian Forster](https://github.com/octo/). [#1131](https://github.com/collectd/collectd/issues/1131)
  - [Tail CSV plugin](Plugin-Tail-CSV "wikilink"): The plugin was fixed to work properly with multiple `Collect` options and a bug got fixed when no `TimeFrom` is specified. Thanks to *Manuel Luis Sanmartín Rozada* and [Florian Forster](https://github.com/octo/). [#1032](https://github.com/collectd/collectd/issues/1032)
  - [TCPConns plugin](Plugin-TCPConns "wikilink"): A memory leak was fixed. Thanks to [Florian Forster](https://github.com/octo/). [#1074](https://github.com/collectd/collectd/issues/1074)
  - [TCPConns plugin](Plugin-TCPConns "wikilink"): An bug causing collectd to enter an inifinite loop on OpenBSD was fixed. Thanks to *Landry Breuil*. [#1094](https://github.com/collectd/collectd/issues/1094)
  - [Threshold plugin](Notifications-and-thresholds "wikilink"): Threshold configuration blocks can now be defined in different files. Thanks to *Michael Salmon*. [#551](https://github.com/collectd/collectd/issues/551)
  - [vmem plugin](Plugin-vmem "wikilink"): Support for pgsteal in recent Linux kernels has been added. Thanks to *Jakub Jankowski*. [#1307](https://github.com/collectd/collectd/issues/1307)
  - [vmem plugin](Plugin-vmem "wikilink"): The DSType for nr\_dirtied and nr\_written was corrected to report a derive. Thanks to *Marek Becka*. [#1072](https://github.com/collectd/collectd/issues/1072)
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Error handling when submitting metrics to the server is now more robust. Thanks to *Sam Pointer*. [#1364](https://github.com/collectd/collectd/issues/1364)
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): Freeing of memory holding HTTP headers during shutdown has been fixed. Thanks to *Tolga Ceylan*.
  - [Write Redis plugin](Plugin-Write-Redis "wikilink"): Multi-Valued key was made easier to parse by adding a `|` character as a delimiter. Thanks to *brianpkelly* and [Florian Forster](https://github.com/octo/). [#1070](https://github.com/collectd/collectd/issues/1070)
  - [Write Redis plugin](Plugin-Write-Redis "wikilink"): The timestamp format was corrected. Thanks to [Florian Forster](https://github.com/octo/).
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): The plugin was will not emit warning about missing "l2\_size" stats anymore. Thanks to *Jan Andres*. [#919](https://github.com/collectd/collectd/issues/919)
  - 152 patches have been applied to numerous plugins and core components, fixing various programming errors which were reported by scan-build, libasan, FBInfer, coverity-scan, clang and gcc-6: Thanks to *Ruben Kerkhof*, [Florian Forster](https://github.com/octo/), [Marc Fournier](https://github.com/mfournier/), *Corey Kosak*, *Laurent*, *Claudius Zingerli* and *Fabien Wernli*.
