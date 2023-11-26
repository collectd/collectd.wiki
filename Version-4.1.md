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

## Changes

### Release 4.1.0

Released on *Saturday, September 01, 2007*.

  - *Build system:* The build system has been changed to automatically disable all plugins, which are missing dependencies. The dependency checking has been removed from the plugins themselves to remove redundancy.
  - *Flexible interval:* The interval of collected data is now sent along with the data itself over the network, so that the interval-settings of server and clients no longer needs to match.
  - [Netlink plugin](Plugin-Netlink "wikilink"): The new `netlink` plugin connects to the Linux kernel using a netlink socket and uses it to query information about interfaces, qdiscs and classes.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): The cache is now dumped to disk in an extra thread to not block data collection.
  - [SNMP plugin](Plugin-SNMP "wikilink"): The new `snmp` plugin can read values from SNMP enabled network devices, such as switches, routers, thermometers, rack monitoring servers, etc. The collectd-snmp(5) manpage documents this plugin.
  - [UnixSock plugin](Plugin-UnixSock "wikilink"): Added the `LISTVAL` command.
  - [XMMS plugin](Plugin-XMMS "wikilink"): The new `xmms` plugin graphs the bitrate and frequency of music played with xmms.

### Release 4.1.1

Released on *Wednesday, September 12, 2007*.

  - *Build system:* The detection of `libnetlink` has been improved.
  - *collectd:* The documentation has been fixed in numerous places.
  - [Exec plugin](Plugin-Exec "wikilink"): Setting the group under which to run a program has been fixed.
  - *collectd:* The `sstrerror` function was improved to work correctly with the broken GNU version of \`strerror\_r'.
  - *collectd:* Write an error message to STDERR when loading of a plugin fails.
  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): Fix the `types` used to submit the values: They still has an \`apcups\_' prefix which doesn't work anymore.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Create new RRD-files with the `begin` time set to whatever the client thinks is `now`..

### Release 4.1.2

Released on *Friday, September 28, 2007*.

  - [APC UPS plugin](Plugin-APC-UPS "wikilink"): Fix reporting of the \`load percent' data.
  - [Wireless plugin](Plugin-Wireless "wikilink"): Correct the handling of cards returning signal and noise quality as percentage.
  - [Perl plugin](Plugin-Perl "wikilink"): Fix a possible buffer overflow in get\_module\_name().
  - *build system:* Further improve the detection of libraries.
  - [Netlink plugin](Plugin-Netlink "wikilink"): Build issues under some older versions of the Linux includes (i. e. Debian Sarge) have been fixed.
  - [SNMP plugin](Plugin-SNMP "wikilink"): Fix a potential segfault when a host times out. Add support for the `timeticks` type.

### Release 4.1.3

Released on *Wednesday, October 24, 2007*.

  - *collectd:* A build issue under Solaris has been resolved by renaming data types.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Use the thread-safe RRD-library if available. Try to be more thread-safe otherwise by locking calls to the library.

### Release 4.1.4

Released on *Thursday, November 08, 2007*.

  - *Build system:* Improve detection of the rrd library, especially if it's in a non-standard location.
  - *Build system:* A bug when parsing the argument for \`--with-libnetsnmp' has been fixed.
  - *collectd:* Implement \`strerror\_r' if the libc doesn't provide it.
  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Fix a bug in the shutdown sequence that might cause a deadlock or delay when shutting down the daemon.
  - [SNMP plugin](Plugin-SNMP "wikilink"): Fix a memory leak.

### Release 4.1.5

Released on *Thursday, December 27, 2007*.

  - [RRDtool plugin](Plugin-RRDtool "wikilink"): Fix a memory leak that only occurred in very-low- memory situations.
  - [Sensors plugin](Plugin-Sensors "wikilink"): Updated the plugin to build and work with version 3 of the libsensors library.

### Release 4.1.6

Released on *Friday, January 11, 2008*.

  - [UnixSock plugin](Plugin-UnixSock "wikilink"): A bug in the unixsock plugin caused it not to set the permission on the socket as documented in the manpage. Thanks to Evgeny Chukreev for fixing this issue.
  - *collectd:* The documentation has been improved.
