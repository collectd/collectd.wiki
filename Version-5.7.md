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

**Version 5.7** has been released on *Monday, December 12<sup>th</sup> 2016*. The newest release is *5.7.1* which as been released on *Monday, January 23<sup>rd</sup> 2017*. This version is currently supported.

## Changes

### Release 5.7.0

  - *Documentation:* The Turbostat plugin section has been improved. Thanks to [Florian Forster](https://github.com/octo/)
  - *Documentation:* The semantics of the `TypesDB` option have been improved. Thanks to [Florian Forster](https://github.com/octo/).
  - *collectd:* A generic interface for parsing the text protocol has been added. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#1749](https://github.com/collectd/collectd/issues/1749)
  - *collectd:* Threads now get named, making them easier to track using tools such as top, ps, etc. Thanks to *Manuel Luis Sanmartín Rozada* and [Marc Fournier](https://github.com/mfournier/). [#547](https://github.com/collectd/collectd/issues/547)
  - [AMQP plugin](Plugin-AMQP "wikilink"), [Write Graphite plugin](Plugin-Write-Graphite "wikilink"), [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): The new `[Graphite]PreserveSeparator` option allows retaining the default dot separator rather than escaping it. Thanks to [Florian Forster](https://github.com/octo/). [#419](https://github.com/collectd/collectd/issues/419)
  - [Battery plugin](Plugin-Battery "wikilink"): A StateFS backend for gathering statistics has been added. Thanks to *Rinigus*. [#1795](https://github.com/collectd/collectd/issues/1795)
  - [CPU plugin](Plugin-CPU "wikilink"): CPU aggregation on AIX was fixed. Thanks to *Chao Yang*. [#1957](https://github.com/collectd/collectd/issues/1957)
  - *Collectd::Unixsock*: Fractional seconds support has been made more robust. Thanks to *Matthias Bethke*. [#2052](https://github.com/collectd/collectd/issues/2052)
  - [DPDKStat plugin](Plugin-DPDKStat "wikilink"): This new plugin collects DPDK interface statistics. Thanks to *Maryam Tahhan*, *Harry van Haaren*, *Taras Chornyi* and *Kim Jones*. [#1649](https://github.com/collectd/collectd/issues/1649)
  - [gRPC plugin](Plugin-gRPC "wikilink"): The `DispatchValues` option has been renamed to `PutValues`. Thanks to [Florian Forster](https://github.com/octo/).
  - [HDDTemp plugin](Plugin-HDDTemp "wikilink"): The 32 devices limit has been removed. Thanks to *Benjamin Gilbert*. [#631](https://github.com/collectd/collectd/issues/631)
  - [Hugepages plugin](Plugin-Hugepages "wikilink"): This new plugin reports the number of used and free hugepages on Linux. Thanks to *Jaroslav Safka*, *Maryam Tahhan*, *Kim Jones* and [Florian Forster](https://github.com/octo/). [#1799](https://github.com/collectd/collectd/issues/1799)
  - [Intel RDT plugin](Plugin-IntelRDT "wikilink"): This new plugin collects statistics exposed by Intel's Resource Director Technology . Thanks to *SerhiyX*. [#1970](https://github.com/collectd/collectd/issues/1970)
  - [memcached plugin](Plugin-memcached "wikilink"): The new `Address` option allows connecting to a different server than specified by the `Host` option. Thanks to *Pavel Rochnyack*. [#1975](https://github.com/collectd/collectd/issues/1975)
  - [nginx plugin](Plugin-nginx "wikilink"): Support for reporting failed connections has been added. Thanks to *Pavel Rochnyack*. [#1609](https://github.com/collectd/collectd/issues/1609)
  - [Perl plugin](Plugin-Perl "wikilink"): Significant internal reworking has been made. The new `RegisterLegacyFlush` option has been added. Thanks to *Pavel Rochnyack*. [#1731](https://github.com/collectd/collectd/issues/1731)
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): Timestamps are now RFC 3339-formatted local time. Thanks to *Igor Peshansky* and *Dave Cunningham*. [#1918](https://github.com/collectd/collectd/issues/1918)
  - [Processes plugin](Plugin-Processes "wikilink"): Internal performance improvements have been made. Thanks to *Pavel Rochnyack*. [#1980](https://github.com/collectd/collectd/issues/1980), [#1981](https://github.com/collectd/collectd/issues/1981)
  - [RRDCacheD plugin](Plugin-RRDCacheD "wikilink"): The plugin now tries to reconnect upon failed operations. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#1959](https://github.com/collectd/collectd/issues/1959)
  - *SpamAssassin*: The plugin can now run in Perl's "tainted mode" (`-T`). Thanks to *Akos Vandra*. [#1962](https://github.com/collectd/collectd/issues/1962)
  - [Tail plugin](Plugin-Tail "wikilink"): Support for calculating latency distribution of matching values has been added. Thanks to *Pavel Rochnyack* and [Florian Forster](https://github.com/octo/). [#1700](https://github.com/collectd/collectd/issues/1700)
  - [Tail plugin](Plugin-Tail "wikilink"): The new `GaugePersist` option has been added. Thanks to [Florian Forster](https://github.com/octo/). [#2015](https://github.com/collectd/collectd/issues/2015)
  - [Target:Set](Target-Set "wikilink"), [Target:Replace](Target-Replace "wikilink"), [Match:RegEx](Match-RegEx "wikilink"): MetaData support has been added . Thanks to *Igor Peshansky*. [#1922](https://github.com/collectd/collectd/issues/1922), [#1923](https://github.com/collectd/collectd/issues/1923), [#1930](https://github.com/collectd/collectd/issues/1930)
  - [turbostat plugin](Plugin-turbostat "wikilink"): The new `LogicalCoreNames` option allows switching to per-core naming rather than per-CPU. Thanks to *Brock Johnson*. [#2056](https://github.com/collectd/collectd/issues/2056)
  - [virt plugin](Plugin-virt "wikilink"): The new `BlockDeviceFormat` and `BlockDeviceFormatBasename` options help controlling the names reported for block-device metrics. Thanks to *Deyan Chepishev*. [#2004](https://github.com/collectd/collectd/issues/2004)
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): A new `DropDuplicateFields` option has been added. Thanks to *Michael Leinartas*. [#1915](https://github.com/collectd/collectd/issues/1915)
  - [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): The `Key Random` setting has been reintroduced. Thanks to [Florian Forster](https://github.com/octo/). [#1977](https://github.com/collectd/collectd/issues/1977)
  - [Write Log plugin](Plugin-Write-Log "wikilink"): Support for formatting output in JSON has been added, using the new `Format` configuration option. Thanks to *Igor Peshansky*. [#1924](https://github.com/collectd/collectd/issues/1924)
  - [Write Prometheus plugin](Plugin-Write-Prometheus "wikilink"): This new plugin publishes values using an embedded HTTP server, in a format compatible with Prometheus' *collectd\_exporter*. Thanks to [Florian Forster](https://github.com/octo/). [#1967](https://github.com/collectd/collectd/issues/1967)

### Release 5.7.1

Released on *Monday, January 23<sup>rd</sup> 2017*.

  - *collectd:* Handling of boolean configuration options has been unified. Thanks to [Sebastian Harl](https://github.com/tokkee/). [#2083](https://github.com/collectd/collectd/issues/2083), [#2098](https://github.com/collectd/collectd/issues/2098)
  - *collectd:* Reporting of internal statistics has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2108](https://github.com/collectd/collectd/issues/2108)
  - *collectd, various plugins:* Bugs and issues reported by *scan-build* and *coverity-scan* have been fixed. Thanks to *Ruben Kerkhof* and [Florian Forster](https://github.com/octo/).
  - *Build system:* Parallel build have been fixed. Thanks to *Ruben Kerkhof*. [#2110](https://github.com/collectd/collectd/issues/2110)
  - [DPDKStat plugin](Plugin-DPDKStat "wikilink"): Portability issues and a double-close bug have been fixed. Thanks to *Ruben Kerkhof* and [Marc Fournier](https://github.com/mfournier/).
  - [Intel RDT plugin](Plugin-IntelRDT "wikilink"): A check for the *libpqos* library version has been added. Thanks to *Serhiy Pshyk*.
  - [NetApp plugin](Plugin-NetApp "wikilink"): Compilation problems have been corrected. Thanks to [Florian Forster](https://github.com/octo/). [#2120](https://github.com/collectd/collectd/issues/2120)
  - [Write Prometheus plugin](Plugin-Write-Prometheus "wikilink"): A memory leak has been fixed. Thanks to *Ruben Kerkhof*.

### Release 5.7.2

*WiP:* Changes up to `edcf39cc377d2de0744412209de4eeb50ca7ed5f`.

  - *Build system:* The [Notify Email plugin](Plugin-Notify-Email "wikilink") is no longer linked with indirect dependencies. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - *collectd:* A race condition when calculating a metric's rate has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#1193](https://github.com/collectd/collectd/issues/1193)
  - [AMQP](Plugin-AMQP "wikilink"), [Exec](Plugin-Exec "wikilink"), [UnixSock](Plugin-UnixSock "wikilink"), [Write Kafka](Plugin-Write-Kafka "wikilink") plugins: Parsing of the [PUTVAL](Plain-text-protocol "wikilink") command with multiple values has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2274](https://github.com/collectd/collectd/issues/2274)
  - [AMQP plugin](Plugin-AMQP "wikilink"): The `ExchangeType` option is now also valid for publishers. Thanks to [Florian Forster](https://github.com/octo/). [#2286](https://github.com/collectd/collectd/issues/2286)
  - [BIND plugin](Plugin-BIND "wikilink"): Fix parsing of the sample time provided by BIND. Previously, the time was assumed to be in the local timezone when in fact it was in UTC. Thanks to *Ed Ravin*. [#1268](https://github.com/collectd/collectd/issues/1268)
  - [BIND plugin](Plugin-BIND "wikilink"): Memory leaks have been fixed. Thanks to *Ruben Kerkhof*. [#2303](https://github.com/collectd/collectd/issues/2303)
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): Handling of arrays has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2266](https://github.com/collectd/collectd/issues/2266)
  - [DPDKStat plugin](Plugin-DPDKStat "wikilink"): Error handling during initialization has been improved. Thanks to *Ruben Kerkhof*.
  - [DPDKStat plugin](Plugin-DPDKStat "wikilink"): Handling of a number of metrics has been improved, for example `rx_q0bytes`. Thanks to *Przemyslaw Szczerbik*. [#2167](https://github.com/collectd/collectd/issues/2167)
  - [Intel RDT plugin](Plugin-IntelRDT "wikilink"): Configuration handling has been changed to be more graceful. Thanks to *Maryam Tahhan*. [#2165](https://github.com/collectd/collectd/issues/2165)
  - [Log Logstash plugin](Plugin-Log-Logstash "wikilink"): If writing the log entry fails, print it to `STDERR` instead. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [LogFile plugin](Plugin-LogFile "wikilink"): If writing to the file fails, print log messages on `STDERR` instead. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [memcachec](Plugin-memcachec "wikilink"), [Tail](Plugin-Tail "wikilink") plugins: A resource leak in the matching infrastructure has been fixed. Thanks to *Krzysztof Matczak*. [#2192](https://github.com/collectd/collectd/issues/2192)
  - [MQTT plugin](Plugin-MQTT "wikilink"): Invalid symbols in topic names are now replaced and a resource leak has been fixed. Thanks to *Denys Fedoryshchenko*. [#2123](https://github.com/collectd/collectd/issues/2123)
  - [Network plugin](Plugin-Network "wikilink"): A potential endless-loop has been fixed. This can be triggered remotely by sending a signed network packet to a server which is not set up to check signatures. Thanks to *Marcin Kozlowski* and *Pavel Rochnyack*. [#2174](https://github.com/collectd/collectd/issues/2174), [#2233](https://github.com/collectd/collectd/issues/2233), [CVE-2017-7401](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-7401)
  - [Perl plugin](Plugin-Perl "wikilink"): A potential double-free has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2278](https://github.com/collectd/collectd/issues/2278)
  - [Processes plugin](Plugin-Processes "wikilink"): A compilation error on AIX has been fixed. Thanks to *Pavel Rochnyack*. [#2210](https://github.com/collectd/collectd/issues/2210)
  - [SMART plugin](Plugin-SMART "wikilink"): A check for the `CAP_SYS_RAWIO` capability has been added. Thanks to [Marc Fournier](https://github.com/mfournier/).
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Error handling in the case that calculating a metric's rate fails has been improved. Previously, the raw counter values were sent to Graphite. Thanks to *Iain Buclaw*. [#2209](https://github.com/collectd/collectd/issues/2209)
  - [Write Prometheus plugin](Plugin-Write-Prometheus "wikilink"): An incorrect use of `realloc(3)` has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2275](https://github.com/collectd/collectd/issues/2275)
