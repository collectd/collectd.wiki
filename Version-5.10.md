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

**Version 5.10.0** has been released on *Nov 15 <sup>th</sup> 2019*.

## Changes

### Release 5.10.0

#### New features

  - [turbostat plugin](Plugin-turbostat "wikilink"): Power metrics update for recent server CPUs. Thanks to *Chris MacNamara*. [#3276](https://github.com/collectd/collectd/issues/3276)
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): New cache values are now read on Linux. Thanks to *Jan-Philipp Litza*. [#3247](https://github.com/collectd/collectd/issues/3247), [#2843](https://github.com/collectd/collectd/issues/2843)
  - [connectivity plugin](Plugin-connectivity "wikilink"): monitor the network interface up/down status via the netlink library. Thanks to *Andrew Bays*. [#2622](https://github.com/collectd/collectd/issues/2622)
  - [sysevent plugin](Plugin-sysevent "wikilink"): A new plugin that monitors rsyslog for system events. Thanks to *Andrew Bays*. [#2624](https://github.com/collectd/collectd/issues/2624)
  - [procevent plugin](Plugin-procevent "wikilink"): A new plugin that monitors process starts/stops via netlink library. Thanks to *Andrew Bays*. [#2623](https://github.com/collectd/collectd/issues/2623)

#### Bug fixes

  - *daemon*: Check if plugin actually loaded before reporting configuration issues. Thanks to *Pavel Rochnyak*. [#3217](https://github.com/collectd/collectd/issues/3217)
  - *daemon*: Recover setlocale() call in src/daemon/collectd.c do\_init(). Thanks to *Pavel Rochnyak*.#3181, [#3214](https://github.com/collectd/collectd/issues/3214)
  - *Build System*: Only include \<sys/sysctl.h\> when needed. Thanks to *Ruben Kerkhof*. [#3298](https://github.com/collectd/collectd/issues/3298)
  - *Build System*: Link to libnsl.so if needed for inet\_ntop(). Thanks to *Dagobert Michelsen*. [#3291](https://github.com/collectd/collectd/issues/3291)
  - *Build System*: Remove double "without" added by commit b781871. Thanks to *Fabrice Fontaine*. [#3261](https://github.com/collectd/collectd/issues/3261)
  - *Build System*: fix compile time issues. Thanks to *Matthias Runge*. [#3179](https://github.com/collectd/collectd/issues/3179), [#3242](https://github.com/collectd/collectd/issues/3242), [#3245](https://github.com/collectd/collectd/issues/3245)
  - *Build System*: Fix activation of snmp\_agent. Thanks to *Fabrice Fontaine*. [#3241](https://github.com/collectd/collectd/issues/3241)
  - *Build System*: Fix bug that leads to CPPFLAGS gets overridden with CFLAGS when libxmms is enabled. Thanks to *Dagobert Michelsen*. [#3207](https://github.com/collectd/collectd/issues/3207)
  - *perl module*: Collectd::Plugins::Openvz: Fix indentation of some closing curlies. Thanks to *Christian Bartolomäus*. [#3239](https://github.com/collectd/collectd/issues/3239)
  - *tree-wide*: Fix a few issues found with LGTM. Thanks to *Ruben Kerkhof*. [#3252](https://github.com/collectd/collectd/issues/3252)
  - *tree-wide*: fix ssnprintf wrapper. Thanks to *Fabien Wernli*. [#3237](https://github.com/collectd/collectd/issues/3237),#3232,#3235,#3236
  - *tree-wide*: Fix make check. Thanks to *Ruben Kerkhof*. [#3306](https://github.com/collectd/collectd/issues/3306)
  - *CI System*: Travis: switch to Bionic. Thanks to *Ruben Kerkhof*. [#3307](https://github.com/collectd/collectd/issues/3307)
  - *CI System*: Travis improvements for MacOS. Thanks to *Ruben Kerkhof*. [#3308](https://github.com/collectd/collectd/issues/3308)
  - [MySQL plugin](Plugin-MySQL "wikilink"): Minor documentation improvements. Thanks to *Christian Bartolomäus*. [#3288](https://github.com/collectd/collectd/issues/3288)
  - [Java plugin](Plugin-Java "wikilink"): Fix typo in an error message. Thanks to *Matthias Runge*. [#3285](https://github.com/collectd/collectd/issues/3285),#3286
  - [sysevent plugin](Plugin-sysevent "wikilink"): Add a few missing calloc result checks in the sysevent\_init function. Thanks to *Andrew Bays*. [#3282](https://github.com/collectd/collectd/issues/3282)
  - [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink"): A bug that caused the first to values to be skipped was fixed. Thanks to *Jan-Philipp Litza*. [#3246](https://github.com/collectd/collectd/issues/3246)
  - [SysLog plugin](Plugin-SysLog "wikilink"): restore previous behaviour: fallback to info for unsupported level. Thanks to *Fabien Wernli*. [#3236](https://github.com/collectd/collectd/issues/3236), [#3238](https://github.com/collectd/collectd/issues/3238)
  - [virt plugin](Plugin-virt "wikilink"): Fix memory leak with libvirt MetadataXPath enabled. Thanks to *Pavel Rochnyak*. [#3225](https://github.com/collectd/collectd/issues/3225),#3228
  - [turbostat plugin](Plugin-turbostat "wikilink"): Fix warnings generated by the turbostat plugin. Thanks to *Ryan Mccabe*. [#3340](https://github.com/collectd/collectd/issues/3340)
  - [GPU Nvidia plugin](Plugin-GPU-Nvidia "wikilink"): Fix build of the plugin. Thanks to *Ruben Kerkhof*. [#3320](https://github.com/collectd/collectd/issues/3320)
