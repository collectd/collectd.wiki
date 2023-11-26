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

**Version 5.8** has been released on *Saturday, November 17<sup>th</sup> 2017*. This version is currently supported.

## Changes

### Release 5.8.0

  - *collectd:* The core daemon is now completely licensed under the *MIT license*.
  - *collectd:* Added daemon option to avoid making BaseDir. Thanks to *Nathaniel Wesley Filardo* and [Florian Forster](https://github.com/octo/). [#2422](https://github.com/collectd/collectd/issues/2422)
  - *collectd:* Global variables have been moved to their own module to make porting *collectd* easier. Thanks to *Sean Campbell*. [#2467](https://github.com/collectd/collectd/issues/2467)
  - *collectd* as well as [Apache](Plugin-Apache "wikilink"), [memcached](Plugin-memcached "wikilink"), [OpenLDAP](Plugin-OpenLDAP "wikilink"), [Perl](Plugin-Perl "wikilink"), [RouterOS](Plugin-RouterOS "wikilink"), [SNMP](Plugin-SNMP "wikilink"), [Tail-CSV](Plugin-Tail-CSV "wikilink") plugins: Free userdata for `plugin_register_complex_read()`. Thanks to *Pavel Rochnyack*. [#2349](https://github.com/collectd/collectd/issues/2349)
  - *Collectd* client library: Added parsing and server code. Thanks to [Florian Forster](https://github.com/octo/). [#2258](https://github.com/collectd/collectd/issues/2258)
  - *Build system:* Dependency on *libltdl* has been removed, support for libtool 1 has been dropped. Thanks to *Ruben Kerkhof*. [#1898](https://github.com/collectd/collectd/issues/1898)
  - *Build system:* The build system has been switched to non-recursive make. Thanks to *Ruben Kerkhof*. [#2085](https://github.com/collectd/collectd/issues/2085)
  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): The plugin's configuration is now optional. Without a `<Plugin />` block reasonable defaults will be used. Thanks to *Pavel Rochnyack*. [#2351](https://github.com/collectd/collectd/issues/2351)
  - [Chrony plugin](Plugin-Chrony "wikilink"): Several issues found when working with a stratum-1 server have been fixed. Thanks to *Miroslav Lichvar*. [#2190](https://github.com/collectd/collectd/issues/2190)
  - [Ceph plugin](Plugin-Ceph "wikilink"): Support for the Ceph version "Luminous" has been added. Thanks to *Aleksei Zakharov*. [#2464](https://github.com/collectd/collectd/issues/2464)
  - [CPU plugin](Plugin-CPU "wikilink") : Linux-specific "guest" states have been added. Thanks to *Xavier G*. [#2439](https://github.com/collectd/collectd/issues/2439)
  - [cURL plugin](Plugin-cURL "wikilink"), [cURL-JSON](Plugin-cURL-JSON "wikilink"), [cURL-XML](Plugin-cURL-XML "wikilink"), [DBI](Plugin-DBI "wikilink"), [FileCount](Plugin-FileCount "wikilink"), [memcachec](Plugin-memcachec "wikilink"), [Oracle](Plugin-Oracle "wikilink"), [PostgreSQL](Plugin-PostgreSQL "wikilink"), [Table](Plugin-Table "wikilink"), [Tail](Plugin-Tail "wikilink"), [Tail CSV](Plugin-Tail-CSV "wikilink") plugins: The ability to configure the `plugin` field of generated metrics has been added. Thanks to *Pavel Rochnyack*. [#1944](https://github.com/collectd/collectd/issues/1944), [#1681](https://github.com/collectd/collectd/issues/1681), [#1558](https://github.com/collectd/collectd/issues/1558)
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink"): Parsing of arrays has been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2281](https://github.com/collectd/collectd/issues/2281)
  - [DPDKEvents plugin](Plugin-DPDKEvents "wikilink"): This new plugin reports link status and keep alive events. Thanks to [Maryam Tahhan](https://github.com/maryamtahhan/), *Harry van Haaren*, *Serhiy Pshyk*, *Kim-Marie Jones*, *Krzysztof Matczak*, *Przemyslaw Szczerbik*, *Christian Ehrhardt* and *Luca Boccassi*. [#2157](https://github.com/collectd/collectd/issues/2157), [#2348](https://github.com/collectd/collectd/issues/2348), [#2400](https://github.com/collectd/collectd/issues/2400), [#2405](https://github.com/collectd/collectd/issues/2405), [#2417](https://github.com/collectd/collectd/issues/2417)
  - [DPDKStat plugin](Plugin-DPDKStat "wikilink"): The plugin has been refactored to make DPDK related utility functions reusable. Thanks to *Krzysztof Matczak*, *Przemyslaw Szczerbik*, *Christian Ehrhardt* and *Luca Boccassi*. [#2130](https://github.com/collectd/collectd/issues/2130), [#2348](https://github.com/collectd/collectd/issues/2348), [#2400](https://github.com/collectd/collectd/issues/2400), [#2405](https://github.com/collectd/collectd/issues/2405), [#2417](https://github.com/collectd/collectd/issues/2417)
  - [DPDKStat plugin](Plugin-DPDKStat "wikilink"): The `LogLevel` and `RteDriverLibPath` config options have been added. Thanks to *Jiri Prokes*. [#2505](https://github.com/collectd/collectd/issues/2505)
  - [E-Mail plugin](Plugin-E-Mail "wikilink") as well as [Exec](Plugin-Exec "wikilink") and [Unixsock](Plugin-UnixSock "wikilink") plugins: Use `_SC_GETPW_R_SIZE_MAX`. Thanks to [Florian Forster](https://github.com/octo/). [#2451](https://github.com/collectd/collectd/issues/2451)
  - [FileCount plugin](Plugin-FileCount "wikilink"): Custom values for reported plugin, type and type instance. Thanks to *Pavel Rochnyack*. [#1979](https://github.com/collectd/collectd/issues/1979)
  - [GenericJMX plugin](Plugin-GenericJMX "wikilink"): Support for `AtomicInteger` and `AtomicLong` has been added. Thanks to *Pierre Mauduit*. [#2158](https://github.com/collectd/collectd/issues/2158)
  - [gRPC plugin](Plugin-gRPC "wikilink"): Support for meta data has been added. Thanks to *Taylor Cramer*. [#2378](https://github.com/collectd/collectd/issues/2378)
  - [IPC plugin](Plugin-IPC "wikilink"): Fixed failed compilation on AIX. Thanks to *Pavel Rochnyack*. [#2357](https://github.com/collectd/collectd/issues/2357)
  - [Intel PMU plugin](Plugin-Intel-PMU "wikilink"): This new plugin collects CPU performance metrics using Intel's *Performance Monitoring Unit* (PMU). Scaling information added to metadata. Thanks to *Serhiy Pshyk* and *Roman Korynkevych*. [#2276](https://github.com/collectd/collectd/issues/2276), [#2398](https://github.com/collectd/collectd/issues/2398), [#2374](https://github.com/collectd/collectd/issues/2374)
  - [Intel RDT plugin](Plugin-IntelRDT "wikilink"): Support for collectd's logging infrastructure has been added. PQoS monitoring groups are being reset on start-up to fix potential previous unclean shutdowns. Thanks to *Roman Korynkevych*. [#2089](https://github.com/collectd/collectd/issues/2089).
  - [IPMI plugin](Plugin-IPMI "wikilink"): Support for *System Event Log* (SEL) has been added. Thanks to *Roman Korynkevych*. [#2091](https://github.com/collectd/collectd/issues/2091)
  - [IPMI plugin](Plugin-IPMI "wikilink"): Support for remote IPMI controllers has been added. Thanks to *Pavel Rochnyack*. [#2024](https://github.com/collectd/collectd/issues/2024)
  - [LVM plugin](Plugin-LVM "wikilink"): A check for the `CAP_SYS_ADMIN` capability has been added. This will give users an informative warning when the process is not running with the required privileges for this plugin. Thanks to [Florian Forster](https://github.com/octo/). [#2426](https://github.com/collectd/collectd/issues/2426), [#2499](https://github.com/collectd/collectd/issues/2499)
  - [mcelog plugin](Plugin-mcelog "wikilink"): This new plugin subscribes to *Machine Check Exceptions* (MCE) and dispatches notifications. Metadata reset. Thanks to [Maryam Tahhan](https://github.com/maryamtahhan/), *Volodymyr Mytnyk*, *Taras Chornyi*, *Krzysztof Matczak* and *Roman Korynkevych*. [#2003](https://github.com/collectd/collectd/issues/2003), [#2246](https://github.com/collectd/collectd/issues/2246), [#2380](https://github.com/collectd/collectd/issues/2380)
  - [MQTT plugin](Plugin-MQTT "wikilink"): Add support for TLS in `Subscriber` blocks. Thanks to [Florian Forster](https://github.com/octo/). [#2434](https://github.com/collectd/collectd/issues/2434)
  - [memcached plugin](Plugin-memcached "wikilink"): Persistent connections have been implemented. Fix hit ratio reporting, add connections rate report. Thanks to *Pavel Rochnyack*. [#2388](https://github.com/collectd/collectd/issues/2388), [#2385](https://github.com/collectd/collectd/issues/2385)
  - [memcached plugin](Plugin-memcached "wikilink"): The *type* of the `listen_disabled` metric has been changed to `total_events`. Thanks to [Florian Forster](https://github.com/octo/). [#2386](https://github.com/collectd/collectd/issues/2386), [#2468](https://github.com/collectd/collectd/issues/2468)
  - [Netlink plugin](Plugin-Netlink "wikilink"): The dropped packets metric has been added. Thanks to *Denys Fedoryshchenko*. [#2053](https://github.com/collectd/collectd/issues/2053)
  - [NFS plugin](Plugin-NFS "wikilink"): Support for NFS 4.2 metrics has been added. Thanks to *Marek Becka*. [#2369](https://github.com/collectd/collectd/issues/2369)
  - [NFS plugin](Plugin-NFS "wikilink"): Config options to ignore specified NFS versions have been added. Thanks to *Christian Bartolomäus*. [#2430](https://github.com/collectd/collectd/issues/2430)
  - [NUT plugin](Plugin-NUT "wikilink"): The `ConnectTimeout`, `ForceSSL`, `VerifyPeer` and `CAPath` options have been added. Thanks to *Pavel Rochnyack* and *Steven Bell*. [#2145](https://github.com/collectd/collectd/issues/2145), [#2354](https://github.com/collectd/collectd/issues/2354)
  - [OpenLDAP plugin](Plugin-OpenLDAP "wikilink"): A segfault after a connection failure has been fixed. Thanks to *Pavel Rochnyack*. [#2377](https://github.com/collectd/collectd/issues/2377)
  - [OpenVPN plugin](Plugin-OpenVPN "wikilink"): Added support for status files from latest OpenVPN-2.4 and possible from future versions. Thanks to *Pavel Rochnyack*. [#2352](https://github.com/collectd/collectd/issues/2352)
  - [OVS Events plugin](Plugin-OVS-Events "wikilink"): This new plugin reports link state changes from *Open vSwitch* (OVS). Thanks to *Volodymyr Mytnyk*. [#1971](https://github.com/collectd/collectd/issues/1971)
  - [OVS Stats plugin](Plugin-OVS-Stats "wikilink"): This new plugin reports bridge / interface statistics from *Open vSwitch* (OVS). Thanks to *Volodymyr Mytnyk* and *Taras Chornyi*. [#2137](https://github.com/collectd/collectd/issues/2137)
  - [Perl plugin](Plugin-Perl "wikilink"): Bugfix, added check of proper interpreter initialization. Thanks to *Pavel Rochnyack*. [#2391](https://github.com/collectd/collectd/issues/2391)
  - [PostgreSQL plugin](Plugin-PostgreSQL "wikilink"): The plugin now sets the `application_name` parameter when connecting to the database. Thanks to *daniacs*. [#2497](https://github.com/collectd/collectd/issues/2497)
  - [Processes plugin](Plugin-Processes "wikilink"): The I/O operations reported for selected processes has been fixed. The metric `ps_disk_octets` has been renamed to `io_octets` because it actually contains the number of I/O operation by the process, not just disk related I/O. Same for `io_ops` (previously `ps_disk_ops`). The new metric `disk_octets` has been added and is reporting *disk* I/O only. Add option to collect the count of active memory maps for Linux processes. The `CollectFileDescriptor` and `CollectContextSwitch` options have been added. Thanks to *Pavel Rochnyack* and to *Wilfried Goesgens*. [#2232](https://github.com/collectd/collectd/issues/2232), [#2454](https://github.com/collectd/collectd/issues/2454), [#1989](https://github.com/collectd/collectd/issues/1989)
  - [Processes](Plugin-Processes "wikilink") and [TCPConns](Plugin-TCPConns "wikilink") plugins: The OpenBSD implementation has been changed to use `kvm_openfiles` with `KVM_NO_FILES`. Thanks to *Jeremie Courreges-Anglas*. [#2061](https://github.com/collectd/collectd/issues/2061)
  - [Python plugin](Plugin-Python "wikilink"): Extend Notification class to include metadata. Thanks to *Volodymyr Mytnyk*. [#2135](https://github.com/collectd/collectd/issues/2135)
  - [Python plugin](Plugin-Python "wikilink"): The `CollectdException` class has been added. This allows to throw an exception without a stack trace being logged. Thanks to *Sven Trenkel*. [#2330](https://github.com/collectd/collectd/issues/2330), [#2346](https://github.com/collectd/collectd/issues/2346)
  - [Sensors plugin](Plugin-Sensors "wikilink"): Support for (electrical) current has been added. Thanks to *Clemens Gruber*. [#2255](https://github.com/collectd/collectd/issues/2255)
  - [SNMP plugin](Plugin-SNMP "wikilink"): Error handling has been improved: a potential double-free is now avoided (potentially leaking memory) and handling of non-failing subtrees has been fixed. Thanks to *Pavel Rochnyack*. [#2449](https://github.com/collectd/collectd/issues/2449)
  - [SNMP plugin](Plugin-SNMP "wikilink"): The `Timeout` and `Retries` config options have been added. Thanks to *Carlos Vicente*. [#1472](https://github.com/collectd/collectd/issues/1472), [#2488](https://github.com/collectd/collectd/issues/2488)
  - [SNMP Agent plugin](Plugin-SNMP-Agent "wikilink"): This new plugin implements an SNMP AgentX subagent that receives and handles queries from SNMP master agent and returns configured metrics. Thanks to *Roman Korynkevych*, *Serhiy Pshyk* and *Pavel Rochnyack*. [#2105](https://github.com/collectd/collectd/issues/2105), [#2362](https://github.com/collectd/collectd/issues/2362)
  - [Synproxy plugin](Plugin-Synproxy "wikilink"): This new plugin provides statistics for Linux SYNPROXY. Thanks to *Marek Bečka*. [#2381](https://github.com/collectd/collectd/issues/2381)
  - [Tail plugin](Plugin-Tail "wikilink"): Allow the calculation of several distributions in one "tail" instance through a "bucket" type. Thanks to *Pavel Rochnyack*. [#2442](https://github.com/collectd/collectd/issues/2442)
  - [turbostat plugin](Plugin-turbostat "wikilink"): Import `msr-index.h` header from Linux and better support for mutliple packages. Thanks to *Vincent Brillault*. [#2445](https://github.com/collectd/collectd/issues/2445), [#2446](https://github.com/collectd/collectd/issues/2446)
  - [Uptime plugin](Plugin-Uptime "wikilink"): Changed implementation to read from `/proc/uptime` instead of `/proc/stat`. Update for Linux and AIX, uptime is read directly using a system call. Update for BSD and Solaris, uptime is calculated by subtracting boot time from current time. Thanks to *Ivan Kurnosov* and *Marcin Jurkowski*. [#2431](https://github.com/collectd/collectd/issues/2431), [#2034](https://github.com/collectd/collectd/issues/2034)
  - [UUID plugin](Plugin-UUID "wikilink"): Support for *libhal* has been removed. Thanks to *Ruben Kerkhof*. [#2080](https://github.com/collectd/collectd/issues/2080)
  - [Varnish plugin](Plugin-Varnish "wikilink"): Extended the varnish plugin with varnish-plus counters. Fixed invalid data source type. Thanks to *Denes Matetelki*. [#2453](https://github.com/collectd/collectd/issues/2453), [#2463](https://github.com/collectd/collectd/issues/2463)
  - [virt plugin](Plugin-virt "wikilink"): The plugin has been updated to use `virConnectListAllDomains()`. Thanks to *Denis Silakov*. [#2051](https://github.com/collectd/collectd/issues/2051)
  - [virt plugin](Plugin-virt "wikilink"): Support for domain tags has been added. Thanks to *Francesco Romani*. [#2048](https://github.com/collectd/collectd/issues/2048)
  - [virt plugin](Plugin-virt "wikilink"): Connection handling has been improved. Thanks to *Francesco Romani*. [#2100](https://github.com/collectd/collectd/issues/2100), [#2101](https://github.com/collectd/collectd/issues/2101)
  - [virt plugin](Plugin-virt "wikilink"): Many metrics have been added, including disk, hypervisor CPU usage, performance monitoring events, domain state, CPU pinning (affinity), file system, and job statistics. Thanks to *Francesco Romani* and *Przemyslaw Szczerbik*. [#2103](https://github.com/collectd/collectd/issues/2103), [#2175](https://github.com/collectd/collectd/issues/2175), [#2168](https://github.com/collectd/collectd/issues/2168)
  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink"): Additional tests have been added. Thanks to [Florian Forster](https://github.com/octo/).
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink"): The `Attribute` and `TTL` options for the KairosDB format have been added. Implementation of "Prefix" option. Thanks to *jaroug*, *Denis Pompilio* and '' Pavel Rochnyack''. [#2199](https://github.com/collectd/collectd/issues/2199), [#2252](https://github.com/collectd/collectd/issues/2252), [#2482](https://github.com/collectd/collectd/issues/2482)
  - [Write MongoDB plugin](Plugin-Write-MongoDB "wikilink"): Memory leaks have been fixed. Thanks to *Saikrishna Arcot*. [#2307](https://github.com/collectd/collectd/issues/2307)
  - [Write Prometheus plugin](Plugin-Write-Prometheus "wikilink"): Label values are now properly escaped. Thanks to [Florian Forster](https://github.com/octo/). [#2035](https://github.com/collectd/collectd/issues/2035)
  - [Write Redis plugin](Plugin-Write-Redis "wikilink"): Add `max_set_duration` to set duration for value. Thanks to *Tomofumi Hayashi*. [#2440](https://github.com/collectd/collectd/issues/2440)
  - [Write Riemann plugin](Plugin-Write-Riemann "wikilink"): Export times with microsecond resolution. Thanks to *mcorbin*. [#2315](https://github.com/collectd/collectd/issues/2315)
  - [Write TSDB plugin](Plugin-Write-TSDB "wikilink"): The options `ResolveInterval` and `ResolveJitter` have been added to control DNS lookup behavior. This prevents DNS flooding in case TSDB is not available. Thanks to *Yves Mettier* and [Florian Forster](https://github.com/octo/). [#2059](https://github.com/collectd/collectd/issues/2059)
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): Header lines are now ignored in the Linux implementation. Thanks to *YmrDtnJu*. [#2097](https://github.com/collectd/collectd/issues/2097)

### Release 5.8.1

Released on *Tuesday, October 23<sup>rd</sup> 2018*.

  - *collectd:* Fix `BaseDir` option. Thanks to *Mariusz Białończyk* and *Pavel Rochnyak*. [#2857](https://github.com/collectd/collectd/issues/2857)
  - *collectd:* improve error handling, check return values. Thanks to [Florian Forster](https://github.com/octo/).
  - *Build System:* use `kstat.h`, when available. Thanks to *Dagobert Michelsen* and *Pavel Rochnyak*. [#2784](https://github.com/collectd/collectd/issues/2784)
  - *Build System:* Fix distcheck on MacOS. Thanks to *Ruben Kerkhof*.
  - *Build System:* add missing include of `"collectd.h"` to fix builds on Solaris. Thanks to *Pavel Rochnyak*.
  - *Build System:* add endianess checks for AIX, fix GCC issue on Mac byteorder, fix byteorder on Solaris, add fallback for endianess conversion. Thanks to *Dagobert Michelsen* (multiple cherry picks from master).
  - *Build System:* Out-of-tree builds have been fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2602](https://github.com/collectd/collectd/issues/2602)
  - *Configuration:* Error handling in the config parsing code has been improved. Thanks to [Florian Forster](https://github.com/octo/).
  - *Documentation:* Fix typo in *collectd.conf(5)*. Thanks to *Pavel Rochnyak*. [#2760](https://github.com/collectd/collectd/issues/2760)
  - *Documentation:* update note on dpdkstat. Thanks to *Maryam Tahhan*. [#2613](https://github.com/collectd/collectd/issues/2613)
  - *Various plugins:* Errors found by the static code analysis tool *Coverity* were fixed. Thanks to [Florian Forster](https://github.com/octo/). [#2559](https://github.com/collectd/collectd/issues/2559), [#2560](https://github.com/collectd/collectd/issues/2560), [#2561](https://github.com/collectd/collectd/issues/2561), [#2562](https://github.com/collectd/collectd/issues/2562), [#2563](https://github.com/collectd/collectd/issues/2563), [#2565](https://github.com/collectd/collectd/issues/2565), [#2568](https://github.com/collectd/collectd/issues/2568), [#2575](https://github.com/collectd/collectd/issues/2575), [#2579](https://github.com/collectd/collectd/issues/2579), [#2580](https://github.com/collectd/collectd/issues/2580), [#2588](https://github.com/collectd/collectd/issues/2588), [#2589](https://github.com/collectd/collectd/issues/2589)
  - [Ceph plugin](Plugin-Ceph "wikilink"): A segfault has been fixed. Thanks to *Aleksei Zakharov* and *Matthias Runge*. [#2572](https://github.com/collectd/collectd/issues/2572)
  - [DF plugin](Plugin-DF "wikilink"): fix memory leak in error case. Thanks to *Takahashi tsc*.
  - [Exec plugin](Plugin-Exec "wikilink"): check return value of `plugin_thread_create()`. Thanks to [Florian Forster](https://github.com/octo/).
  - [Exec plugin](Plugin-Exec "wikilink"): Handling of large groups has been fixed. Thanks to *Sridhar Mallem*. [#2696](https://github.com/collectd/collectd/issues/2696)
  - [Exec plugin](Plugin-Exec "wikilink"): Incorrect use of \*putenv(3)\* has been fixed. Thanks to *Daniel Vrátil*.
  - [Exec plugin](Plugin-Exec "wikilink"): A deadlock related to setting environment variables after \*fork()\* has been fixed. Thanks to *Daniel Vrátil*.
  - [Intel PMU plugin](Plugin-Intel-PMU "wikilink"): add core groups feature. Thanks to *Kamil Wiatrowski*. [#2681](https://github.com/collectd/collectd/issues/2681)
  - [Intel PMU plugin](Plugin-Intel-PMU "wikilink"): fix compatibility issue with collectd 5.8. Thanks to *Kamil Wiatrowski*.
  - [Intel PMU plugin](Plugin-Intel-PMU "wikilink"): fix possible `NULL` pointer dereference. Thanks to *Kamil Wiatrowski*. [#2676](https://github.com/collectd/collectd/issues/2676)
  - [IPMI plugin](Plugin-IPMI "wikilink"): A segfault caused by a wrong data type has been fixed. Thanks to *Mariusz Szafrański*. [#2742](https://github.com/collectd/collectd/issues/2742)
  - [IPMI plugin](Plugin-IPMI "wikilink"): The sensor configuration option has been fixed. Thanks to *Pavel Rochnyak*. [#2629](https://github.com/collectd/collectd/issues/2629)
  - [memcached plugin](Plugin-memcached "wikilink"): A deadlock situation has been fixed. Thanks to *Pavel Rochnyak*. [#2612](https://github.com/collectd/collectd/issues/2612)
  - [NFS plugin](Plugin-NFS "wikilink"): Support for NFSv4 has been fixed. Thanks to *Jan-Philipp Litza*. [#2076](https://github.com/collectd/collectd/issues/2076)
  - [NTPd plugin](Plugin-NTPd "wikilink"): A memory leak in the error handling path has been fixed. Thanks to *Ruben Kerkhof*. [#2942](https://github.com/collectd/collectd/issues/2942)
  - [OVS Stats plugin](Plugin-OVS-Stats "wikilink"): A deadlock situation has been fixed. Thanks to *Volodymyr Mytnyk*. [#2590](https://github.com/collectd/collectd/issues/2590)
  - [OVS Stats plugin](Plugin-OVS-Stats "wikilink"): Fix reconnect after thread terminated. Thanks to *Volodymyr Mytnyk* and *Maryam Tahhan*. [#2574](https://github.com/collectd/collectd/issues/2574)
  - [Perl plugin](Plugin-Perl "wikilink"): A compilation failure has been fixed. Thanks to *Pavel Rochnyak*. [#2732](https://github.com/collectd/collectd/issues/2732)
  - [Perl plugin](Plugin-Perl "wikilink"): Fix exporting notification meta data. Thanks to [Florian Forster](https://github.com/octo/).
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Handling of very large `GAUGE` metrics has been fixed. Thanks to *Miroslav Lichvar*. [#2566](https://github.com/collectd/collectd/issues/2566)
  - [Tail plugin](Plugin-Tail "wikilink"): Several regressions have been fixed. Thanks to *Pavel Rochnyak*. [#2535](https://github.com/collectd/collectd/issues/2535), [#2587](https://github.com/collectd/collectd/issues/2587), [#2611](https://github.com/collectd/collectd/issues/2611)
  - [turbostat plugin](Plugin-turbostat "wikilink"): A potential segfault due to an incorrect \*free()\* has been fixed. Thanks to *Ruben Kerkhof*. [#2948](https://github.com/collectd/collectd/issues/2948)
  - [UUID plugin](Plugin-UUID "wikilink"): Fix hostname setting. Thanks to *Pavel Rochnyak*. [#2723](https://github.com/collectd/collectd/issues/2723)
  - [virt plugin](Plugin-virt "wikilink"): A segfault during error handling has been fixed. Thanks to *Ruben Kerkhof*. [#2919](https://github.com/collectd/collectd/issues/2919)
  - [Write Kafka plugin](Plugin-Write-Kafka "wikilink"): A build failure due to a deprecated API call has been fixed. Thanks to *Pavel Rochnyak*. [#2607](https://github.com/collectd/collectd/issues/2607), [#2628](https://github.com/collectd/collectd/issues/2628), [#2640](https://github.com/collectd/collectd/issues/2640)
  - [Write Prometheus plugin](Plugin-Write-Prometheus "wikilink"): Fix `MHD_USE_INTERNAL_POLLING_THREAD` flag in newer libmicrohttpd. Thanks to *Pavel Rochnyak*. [#2849](https://github.com/collectd/collectd/issues/2849)
  - [Write Prometheus plugin](Plugin-Write-Prometheus "wikilink"): set `SO_REUSEADDRESS` on listening socket. Thanks to *Pavel Rochnyak*. [#2570](https://github.com/collectd/collectd/issues/2570), [#2673](https://github.com/collectd/collectd/issues/2673)
