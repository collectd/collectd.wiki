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

**Version 5.6** has been released on *Sunday, September 11<sup>th</sup> 2016*. The newest release is *5.6.2* which as been released on *Wednesday, November 30<sup>th</sup> 2016*. This version is currently supported.

## Changes

### Release 5.6.0

Released on *Sunday, September 11<sup>th</sup> 2016*.

  - *Build system:* An option to to avoid building the [DF plugin](Plugin-DF "wikilink") against XFS has been added. Thanks to *Ruben Kerkhof*. [#1878](https://github.com/collectd/collectd/issues/1878)
  - *Build system:* Autoconf ≥ 2.60, a C99-capable compiler and *pkg-config* are now required. Thanks to *Ruben Kerkhof*.
  - *Build system:* Building with `-Werror` is now optional. Thanks to *Ruben Kerkhof*. [#1222](https://github.com/collectd/collectd/issues/1222)
  - *Build system:* Many compilation issues on non-Linux platforms have been fixed, leading to wider plugin support. Thanks to *Ruben Kerkhof*, *Dagobert Michelsen*, *Havard Eidnes* and *Robert Viduya*.
  - *Build system:* The configuration summary now also ends up in config.log. Thanks to [Sebastian Harl](https://github.com/tokkee/).
  - *collectd:* All command-line options now override global options from the config file. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#366](https://github.com/collectd/collectd/issues/366)
  - *collectd:* A number of unit tests for commonly used functions have been added. Thanks to [Florian Forster](https://github.com/octo/).
  - *collectd:* Plugins start up and read timeouts are now logged. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1293](https://github.com/collectd/collectd/issues/1293), [#1254](https://github.com/collectd/collectd/issues/1254)
  - *collectd:* Support for a timeout has been added to `FLUSH` callbacks. Thanks to *Manuel Luis Sanmartín Rozada*.
  - *collectd:* The `-T` command line switch now reports more errors. Thanks to *Corey Kosak*. [#1642](https://github.com/collectd/collectd/issues/1642)
  - *collectd:* The max size of value list elements (`DATA_MAX_NAME_LEN`) has been doubled and is now configurable at build time. Thanks to *Amy Lin*, [Florian Forster](https://github.com/octo/) and *Radu Brumariu*. [#1120](https://github.com/collectd/collectd/issues/1120)
  - *Set target:* The `MetaData` option has been added. Thanks to *Yves Mettier* and *Kevin Bowling*. [#1106](https://github.com/collectd/collectd/issues/1106), [#1656](https://github.com/collectd/collectd/issues/1656), [#1913](https://github.com/collectd/collectd/issues/1913)
  - [AMQP plugin](Plugin-AMQP "wikilink"), [Write HTTP plugin](Plugin-Write-HTTP "wikilink"), [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): Support for libyajl \< 2 has been added. Thanks to [Florian Forster](https://github.com/octo/).
  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): Parsing of end markers has been fixed. Thanks to [Florian Forster](https://github.com/octo/) [#617](https://github.com/collectd/collectd/issues/617)
  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): The `PersistentConnection` option has been added. Thanks to [Florian Forster](https://github.com/octo/) [#617](https://github.com/collectd/collectd/issues/617)
  - [Ceph plugin](Plugin-Ceph "wikilink"), [DNS plugin](Plugin-DNS "wikilink"), [Exec plugin](Plugin-Exec "wikilink"), [IPTables plugin](Plugin-IPTables "wikilink"), [Ping plugin](Plugin-Ping "wikilink"), [turbostat plugin](Plugin-turbostat "wikilink"): When running unprivileged, these plugins will now warn about insuffiscient permissions or *capabilities(7)*. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1530](https://github.com/collectd/collectd/issues/1530)
  - [Chrony plugin](Plugin-Chrony "wikilink"): This new plugin collects NTP data from the *chrony* NTP server. Thanks to *Claudius Zingerli*. [#1548](https://github.com/collectd/collectd/issues/1548)
  - [cpusleep plugin](Plugin-cpusleep "wikilink"): This new plugin measures time spent by CPU in deep sleep mode. Thanks to *Rinigus*. [#1826](https://github.com/collectd/collectd/issues/1826)
  - [CPU plugin](Plugin-CPU "wikilink"): The `ReportNumCpu` option has been added. Thanks to *Fabien Wernli*.
  - [cURL plugin](Plugin-cURL "wikilink"), [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"), [cURL-XML plugin](Plugin-cURL-XML "wikilink"): The new `Statistics` reports various per-HTTP connection timers. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#1004](https://github.com/collectd/collectd/issues/1004)
  - [DBI plugin](Plugin-DBI "wikilink"): The `Interval` option has been added to `Database` blocks. Thanks to *Michal Bebjak*.
  - [Disk plugin](Plugin-Disk "wikilink"): Support for *FreeBSD* has been added. Thanks to *Xin Li*, *Brad Davis*, *Ruben Kerfhof* and *Kevin Bowling*.
  - [Empty Counter match](Match-Empty-Counter "wikilink"): Support for derives has been implemented. Thanks to [Florian Forster](https://github.com/octo/). [#1813](https://github.com/collectd/collectd/issues/1813)
  - [GenericJMX plugin](Plugin-GenericJMX "wikilink"): Support for TabularData and the `PluginName` option have been added. Thanks to *David Crane*. [#1290](https://github.com/collectd/collectd/issues/1290), [#1291](https://github.com/collectd/collectd/issues/1291)
  - [GPS plugin](Plugin-GPS "wikilink"): This new plugin reports the number of sattelites seen by and precision of a GPS receiver. Thanks to *Nicolas Jourden*. [#1346](https://github.com/collectd/collectd/issues/1346)
  - [gRPC plugin](Plugin-gRPC "wikilink"): This new client and server plugin allows sending and receiving metrics using the gRPC protocol. Comparable to the [UnixSock plugin](Plugin-UnixSock "wikilink"), but using TCP and TLS. Thanks to [Sebastian Harl](https://github.com/tokkee/) and [Florian Forster](https://github.com/octo/).
  - [Interface plugin](Plugin-Interface "wikilink"): Reporting dropped packets has been added. Thanks to *Marc Falzon*. [#1555](https://github.com/collectd/collectd/issues/1555)
  - [Interface plugin](Plugin-Interface "wikilink"): The `ReportInactive` has been added, letting users skip inactive network interfaces. Thanks to *Rinigus*. [#1791](https://github.com/collectd/collectd/issues/1791)
  - [Interface plugin](Plugin-Interface "wikilink"): The new, Solaris-only `UniqueName` option has been added. Thanks to *Yoga Ramalingam*. [#1416](https://github.com/collectd/collectd/issues/1416)
  - [Lua plugin](Plugin-Lua "wikilink"): This new language binding allows writing plugins using the Lua programming language. Thanks to *Julien Ammous*, [Florian Forster](https://github.com/octo/) and *Ruben Kerkhof*.
  - [Memory plugin](Plugin-Memory "wikilink"): Reporting of ARC memory on Solaris has been added. Thanks to *Brian ONeill*.
  - [MQTT plugin](Plugin-MQTT "wikilink"): This new plugin sends metrics to and/or receives metrics from an MQTT broker. Thanks to *Marc Falzon*, *Jan-Piet Mens*, *Nicholas Humfrey* and [Florian Forster](https://github.com/octo/). [#805](https://github.com/collectd/collectd/issues/805), [#1124](https://github.com/collectd/collectd/issues/1124)
  - [MySQL plugin](Plugin-MySQL "wikilink"): Connection to the database server can now be done over SSL. Thanks to *Brian Lalor*. [#1256](https://github.com/collectd/collectd/issues/1256)
  - [MySQL plugin](Plugin-MySQL "wikilink"): Monitoring slow queries has been added. Thanks to *skob*. [#1773](https://github.com/collectd/collectd/issues/1773)
  - [MySQL plugin](Plugin-MySQL "wikilink"): *mysql\_bpool\_pages-flushed* has been renamed to *mysql\_bpool\_counters-pages\_flushed* because the value is cumulative. Thanks to *Marek Becka*.
  - [MySQL plugin](Plugin-MySQL "wikilink"): Support for Galera statistics has been added. Thanks to *Rachid Zarouali*. [#1849](https://github.com/collectd/collectd/issues/1849)
  - [MySQL plugin](Plugin-MySQL "wikilink"): Support for InnoDB metrics was improved. Thanks to *Aman Gupta*. [#1111](https://github.com/collectd/collectd/issues/1111)
  - [MySQL plugin](Plugin-MySQL "wikilink"): The `mysql_sort` type has been split into 3 different types. Thanks to *Pavel Rochnyack*. [#1592](https://github.com/collectd/collectd/issues/1592)
  - [Network plugin](Plugin-Network "wikilink"): Decryption error logging has been improved. Thanks to *Pavel Rochnyack*. [#1735](https://github.com/collectd/collectd/issues/1735)
  - [Notify Nagios plugin](Plugin-Notify-Nagios "wikilink"): This new plugin sends notifications to *Nagios* as a passive check result. Thanks to [Florian Forster](https://github.com/octo/).
  - [NTPd plugin](Plugin-NTPd "wikilink"): The plugin now detects if the ntp daemon reports nanoseconds instead of microseconds. Thanks to *Matwey V. Kornilov*. [#1783](https://github.com/collectd/collectd/issues/1783)
  - [OpenLDAP plugin](Plugin-OpenLDAP "wikilink"): Several connection-related improvements have been made. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1308](https://github.com/collectd/collectd/issues/1308)
  - [OpenLDAP plugin](Plugin-OpenLDAP "wikilink"): Support for "simple authentication" has been added. Thanks to *Marek Becka*. [#1087](https://github.com/collectd/collectd/issues/1087)
  - [Ping plugin](Plugin-Ping "wikilink"): The `Size` option has been added, allowing the ICMP data payload size to be configured. Thanks to *Witold Baryluk*. [#1395](https://github.com/collectd/collectd/issues/1395)
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"), [DBI plugin](Plugin-DBI "wikilink"), [Oracle plugin](Plugin-Oracle "wikilink"): The new `PluginInstanceFrom` option has been added. Thanks to *Pavel Rochnyack*. [#1707](https://github.com/collectd/collectd/issues/1707)
  - [PowerDNS plugin](Plugin-PowerDNS "wikilink"): The recursor metrics have been updated to 3.7.3 and missing rr types have been added. Thanks to *Ruben Kerkhof*.
  - [Processes plugin](Plugin-Processes "wikilink"): Counting of context switches was added for Linux. Thanks to *Manuel Luis Sanmartín Rozada*. [#1036](https://github.com/collectd/collectd/issues/1036)
  - [Processes plugin](Plugin-Processes "wikilink"): Improve reliability of thread counts on Linux. Thanks to *Manuel Luis Sanmartín Rozada*.
  - [Python plugin](Plugin-Python "wikilink"): Minimal Python version requirement has been bumped to 2.6. *Thanks to Ruben Kerkhof*. [#1864](https://github.com/collectd/collectd/issues/1864)
  - [Redis plugin](Plugin-Redis "wikilink"): Several additional metrics are now collected. Thanks to *Marc Falzon* and *Matteo Contrini*. [#1807](https://github.com/collectd/collectd/issues/1807), [#1483](https://github.com/collectd/collectd/issues/1483)
  - [Sensors plugin](Plugin-Sensors "wikilink"): The `UseLabels` option has been added. Thanks to *Christian Fetzer*.
  - [SMART plugin](Plugin-SMART "wikilink"): The new `IgnoreSleepMode` option has been added. Thanks to *Scott Talbert*. [#1770](https://github.com/collectd/collectd/issues/1770)
  - [SMART plugin](Plugin-SMART "wikilink"): The new `UseSerial` option allows identifying devices in a stable way. Thanks to *Scott Talbert*. [#1794](https://github.com/collectd/collectd/issues/1794)
  - [SNMP plugin](Plugin-SNMP "wikilink"): The `IpAddress` can now be used for instances. Thanks to *Vincent Bernat*. [#1397](https://github.com/collectd/collectd/issues/1397)
  - [StatsD plugin](Plugin-StatsD "wikilink"): Latency calculation histogram is now able to shrink automatically to optimal size. Thanks to *Pavel Rochnyack*. [#1622](https://github.com/collectd/collectd/issues/1622)
  - [StatsD plugin](Plugin-StatsD "wikilink"): The `CounterSum` option has been added. Thanks to [Florian Forster](https://github.com/octo/). [#929](https://github.com/collectd/collectd/issues/929), [#1282](https://github.com/collectd/collectd/issues/1282), [#1311](https://github.com/collectd/collectd/issues/1311)
  - [UUID plugin](Plugin-UUID "wikilink"): The plugin now also looks in in smbios system table and `/sys/class/dmi`. Thanks to *Ruben Kerkhof*. [#1490](https://github.com/collectd/collectd/issues/1490)
  - [virt plugin](Plugin-virt "wikilink"): The `PluginInstanceFormat` option has been added. Thanks to *Ruben Kerkhof*. [#1100](https://github.com/collectd/collectd/issues/1100)
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): The `ReconnectInterval` option has been added. Thanks to *Toni Moreno* and [Florian Forster](https://github.com/octo/).
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): A KairosDB formatter has been added. Thanks to *Aurélien Rougemont*. [#1809](https://github.com/collectd/collectd/issues/1809)
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): Notifications are now handled by this plugin. Thanks to [Florian Forster](https://github.com/octo/).
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): The `LogHttpError` option has been added. Thanks to *vzubko*.
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): The new `Headers` option allows setting custom HTTP headers in outgoing requests. Thanks to *Brandon Arp*. [#1634](https://github.com/collectd/collectd/issues/1634)
  - [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): Key handling has been made more comprehensive and reliable. Thanks to [Florian Forster](https://github.com/octo/), *Pierre-Yves Ritschard* and *Vincent Bernat*. [#1765](https://github.com/collectd/collectd/issues/1765), [#1695](https://github.com/collectd/collectd/issues/1695), [#1393](https://github.com/collectd/collectd/issues/1393)
  - [Write Redis plugin](Plugin-Write-Redis "wikilink"): The `Database`, `MaxSetSize`, `Prefix` and `StoreRates` options have been added. Thanks to *Brian Kelly* and *Sebastian Pfahl*.
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): The new `BatchFlushTimeout` and `Timeout` option have been added. Thanks to *Pierre-Yves Ritschard* and *Gergely Nagy*.
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): This plugin now requires the riemann-c-client library, version 1.6.0+. This adds support for submitting values to Riemann over TLS. Thanks to *Gergely Nagy*. [#986](https://github.com/collectd/collectd/issues/986)
  - [Write TSDB plugin](Plugin-Write-TSDB "wikilink"), [Write Sensu plugin](Plugin-Write-Sensu "wikilink"), [Write Riemann plugin](Plugin-Write-Riemann "wikilink"), [Write Graphite plugin](Plugin-Write-Graphite "wikilink"), [Write TSDB plugin](Plugin-Write-TSDB "wikilink"): TCP keepalive is now enabled, helping graceful recovery from unclean network disconnections. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1549](https://github.com/collectd/collectd/issues/1549)
  - [xencpu plugin](Plugin-xencpu "wikilink"): This new plugin collects XEN Hypervisor CPU stats. Thanks to *Pavel Rochnyack*. [#1608](https://github.com/collectd/collectd/issues/1608)
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): Several new statistics have been added and a couple of obsolete ones removed. Thanks to *Brad Davis*, *Brian ONeill* and *Ruben Kerkhof*.
  - [Zone plugin](Plugin-Zone "wikilink"): This new plugin reads per-zone CPU usage on *Solaris*. Thanks to *Mathijs Mohlmann* and *Dagobert Michelsen*.

### Release 5.6.1

Released on *Friday, October 7<sup>th</sup> 2016*.

  - *Build system:* Unnecessary linking of the [Write Graphite plugin](Plugin-Write-Graphite "wikilink") with *libyajl* has been removed. Thanks to [Marc Fournier](https://github.com/mfournier/). [Debian#839771](https://bugs.debian.org/839771), [#1976](https://github.com/collectd/collectd/issues/1976)
  - *collectd:* A bug in the `FlushInterval` option that caused a segmentation fault in the [Write HTTP plugin](Plugin-Write-HTTP "wikilink") has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#1954](https://github.com/collectd/collectd/issues/1954)
  - [Apache plugin](Plugin-Apache "wikilink"): A syntax error has been fixed. Thanks to [Florian Forster](https://github.com/octo/).
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): A segmentation fault that occurred when handling JSON with unexpected structure has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#1896](https://github.com/collectd/collectd/issues/1896)
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): Handling of `NULL` values in the `query_plans` and `query_plans_by_table` queries has been fixed. Thanks to *Bernd Zeimetz*. [#1905](https://github.com/collectd/collectd/issues/1905)
  - [RRDCacheD plugin](Plugin-RRDCacheD "wikilink"): Reconnection behavior has been added. Thanks to [Sebastian Harl](https://github.com/tokkee/). [Debian#657877](https://bugs.debian.org/657877)
  - [VServer plugin](Plugin-VServer "wikilink"): Use of a deprecated API (`readdir_r()`) has been fixed. Thanks to [Sebastian Harl](https://github.com/tokkee/).
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Make default values configurable at compile time again. Thanks to [Florian Forster](https://github.com/octo/). [#1953](https://github.com/collectd/collectd/issues/1953)
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): A bug has been fixed that lead to *flush* callbacks being registered twice. Thanks to [Florian Forster](https://github.com/octo/). [#1955](https://github.com/collectd/collectd/issues/1955)

### Release 5.6.2

Released on *Wednesday, November 30<sup>th</sup> 2016*.

  - *collectd:* A compile error on AIX has been fixed: `MSG_DONTWAIT` is not available on AIX. Thanks to *Chao Yang*.
  - *collectd:* The capability checking has been rewritten to be more portable. Thanks to [Florian Forster](https://github.com/octo/). [#2009](https://github.com/collectd/collectd/issues/2009)
  - *collectd.conf(5):* Various typos have been fixed. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - *collectd-tg:* Incorrect usage of `nanosleep()` has been fixed which caused the tool to sleep (almost) indefinitely. Thanks to [Florian Forster](https://github.com/octo/).
  - *Build system:* Detection of the Java environment has been made deterministic to allow for reproducible builds. Thanks to [Marc Fournier](https://github.com/mfournier/). [#1523](https://github.com/collectd/collectd/issues/1523)
  - *Build system:* Detection of the Lua headers has been improved. Thanks to *Ruben Kerkhof*.
  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): Unavailable metrics are now skipped instead of reported as 0 (zero). Thanks to [Florian Forster](https://github.com/octo/). [#2025](https://github.com/collectd/collectd/issues/2025)
  - [Modbus plugin](Plugin-Modbus "wikilink"): Build issues on FreeBSD have been fixed. Thanks to [Florian Forster](https://github.com/octo/).
  - [OpenVPN plugin](Plugin-OpenVPN "wikilink"): Gracefully handle empty configurations. Thanks to *Pavel Rochnyack*. [#1932](https://github.com/collectd/collectd/issues/1932)
  - [PowerDNS plugin](Plugin-PowerDNS "wikilink"): The "recursor command" has been fixed so PowerDNS can correctly parse all requested fields. Thanks to *Ruben Kerkhof*.
  - [Write Graphite](Plugin-Write-Graphite "wikilink") and [AMQP](Plugin-AMQP "wikilink") plugins: A bug that could lead to a missing null-termination has been fixed. Thanks to *Markus Linnala*.
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): A logic error when checking the correctness of the *data set* has been fixed. Thanks to *Pavel Rochnyack*. [#1996](https://github.com/collectd/collectd/issues/1996)
  - [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): The `Key Random` config option has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#1977](https://github.com/collectd/collectd/issues/1977)
  - [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): Support for *librdkafka* 0.9.0 has been added. Thanks to [Florian Forster](https://github.com/octo/).
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): Build issues on Solaris have been fixed. Thanks to [Florian Forster](https://github.com/octo/).
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): A duplicate metric has been removed. Thanks to *Ruben Kerkhof*. [#1963](https://github.com/collectd/collectd/issues/1963)

### Release 5.6.3

Released on *Friday, October 6<sup>th</sup> 2017*.

  - *collectd:* support for boolean string config values has been reintroduced. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#2083](https://github.com/collectd/collectd/issues/2083), [#2098](https://github.com/collectd/collectd/issues/2098)
  - *collectd:* The capability checking has been changed to use `cap_get_proc()`. Thanks to [Marc Fournier](https://github.com/mfournier/). [#2151](https://github.com/collectd/collectd/issues/2151)
  - *Documentation:* A section documenting *ignore lists* has been added to *collectd.conf(5)*. Thanks to [Florian Forster](https://github.com/octo/).
  - [AMQP plugin](Plugin-AMQP "wikilink"): The `ExchangeType` option is now also valid for publishers. Thanks to [Florian Forster](https://github.com/octo/). [#2286](https://github.com/collectd/collectd/issues/2286)
  - [Apache](Plugin-Apache "wikilink"), [Ascent](Plugin-Ascent "wikilink"), [BIND](Plugin-BIND "wikilink"), [cURL](Plugin-cURL "wikilink"), [cURL-JSON](Plugin-cURL-JSON "wikilink"), [cURL-XML](Plugin-cURL-XML "wikilink"), [nginx](Plugin-nginx "wikilink"), [Write HTTP](Plugin-Write-HTTP "wikilink") plugins: Handling of URLs that redirect elsewhere has been fixed. Thanks to *Pavel Rochnyack*. [#2328](https://github.com/collectd/collectd/issues/2328)
  - [BIND plugin](Plugin-BIND "wikilink"): Fix parsing of the sample time provided by BIND. Previously, the time was assumed to be in the local time zone when in fact it was in UTC. Thanks to *Ed Ravin*. [#1268](https://github.com/collectd/collectd/issues/1268)
  - [BIND plugin](Plugin-BIND "wikilink"): Memory leaks have been fixed. Thanks to *Ruben Kerkhof*. [#2303](https://github.com/collectd/collectd/issues/2303)
  - [Chrony plugin](Plugin-Chrony "wikilink"): Build flags have been fixed. Thanks to *Thomas Jost* and [Marc Fournier](https://github.com/mfournier/). [#2133](https://github.com/collectd/collectd/issues/2133)
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): The timeout value has been changed to default to the collection interval. This fixes a regression. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): Handling of arrays has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2266](https://github.com/collectd/collectd/issues/2266)
  - [DBI plugin](Plugin-DBI "wikilink"): Memory leaks at shutdown have been fixes. Thanks to *Pavel Rochnyack* and [Florian Forster](https://github.com/octo/).
  - [E-Mail](Plugin-E-Mail "wikilink"), [Exec](Plugin-Exec "wikilink"), [UnixSock](Plugin-UnixSock "wikilink") plugins: Group ID lookup on systems with many groups has been fixed. Thanks to *Ruben Kerkhof* and [Florian Forster](https://github.com/octo/). [#2208](https://github.com/collectd/collectd/issues/2208)
  - [IPC plugin](Plugin-IPC "wikilink"): A compilation error on AIX has been fixed. Thanks to *Pavel Rochnyack*. [#2305](https://github.com/collectd/collectd/issues/2305)
  - [LogFile plugin](Plugin-LogFile "wikilink"): If writing to the file fails, print log messages on `STDERR` instead. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [Log Logstash plugin](Plugin-Log-Logstash "wikilink"): If writing the log entry fails, print it to `STDERR` instead. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [memcachec](Plugin-memcachec "wikilink"), [Tail](Plugin-Tail "wikilink") plugins: A resource leak in the matching infrastructure has been fixed. Thanks to *Krzysztof Matczak*. [#2192](https://github.com/collectd/collectd/issues/2192)
  - [MQTT plugin](Plugin-MQTT "wikilink"): Invalid symbols in topic names are now replaced and a resource leak has been fixed. Thanks to *Denys Fedoryshchenko*. [#2123](https://github.com/collectd/collectd/issues/2123)
  - [Network plugin](Plugin-Network "wikilink"): A potential endless-loop has been fixed. This can be triggered remotely by sending a signed network packet to a server which is not set up to check signatures. Thanks to *Marcin Kozlowski* and *Pavel Rochnyack*. [#2174](https://github.com/collectd/collectd/issues/2174), [#2233](https://github.com/collectd/collectd/issues/2233), [CVE-2017-7401](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-7401)
  - [Network plugin](Plugin-Network "wikilink"): A use-after-free has been fixed. Thanks to *Pavel Rochnyack*. [#2375](https://github.com/collectd/collectd/issues/2375)
  - [Notify Email plugin](Plugin-Notify-Email "wikilink"): The plugin is no longer explicitly linked against *libssl* and *libcrypto*, relies on *libesmtp* being linked correctly. Thanks to [Marc Fournier](https://github.com/mfournier/). [Debian#852924](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=852924)
  - [NTPd plugin](Plugin-NTPd "wikilink"): Calculation of loop offset and error has been fixed. Thanks to *Neil Wilson*. [#2188](https://github.com/collectd/collectd/issues/2188)
  - [OpenLDAP plugin](Plugin-OpenLDAP "wikilink"): An incorrect use of the *ldap* library, leading to a crash, has been fixed. Thanks to [Marc Fournier](https://github.com/mfournier/). [#2331](https://github.com/collectd/collectd/issues/2331)
  - [Perl plugin](Plugin-Perl "wikilink"): A potential double-free has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2278](https://github.com/collectd/collectd/issues/2278)
  - [Perl plugin](Plugin-Perl "wikilink"): Print an error when an incorrect configuration is encountered. Thanks to *Pavel Rochnyack*. [#927](https://github.com/collectd/collectd/issues/927)
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Incorrect handling of the flushes *timeout* option has been fixed. Handling of the `RandomTimeout` has been fixed. Thanks to *Pavel Rochnyack*. [#2363](https://github.com/collectd/collectd/issues/2363)
  - [SMART plugin](Plugin-SMART "wikilink"): Some warning messages have been removed and the code has been cleaned up. Thanks to [Florian Forster](https://github.com/octo/). [#2062](https://github.com/collectd/collectd/issues/2062)
  - [SMART plugin](Plugin-SMART "wikilink"): A check for the `CAP_SYS_RAWIO` capability has been added. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [SNMP plugin](Plugin-SNMP "wikilink"): A double free has been fixed. Thanks to *Pavel Rochnyack*. [#2291](https://github.com/collectd/collectd/issues/2291)
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Error handling in the case that calculating a metric's rate fails has been improved. Previously, the raw counter values were sent to Graphite. Thanks to *Iain Buclaw*. [#2209](https://github.com/collectd/collectd/issues/2209)
  - [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): A 32 bit random number is now used when formatting a random key. Thanks to [Florian Forster](https://github.com/octo/). [#2074](https://github.com/collectd/collectd/issues/2074)
