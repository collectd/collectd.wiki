[List-of-versions](List-of-versions "wikilink")

  - [Version-3.11](Version-3.11 "wikilink")
  - [Version-3.10](Version-3.10 "wikilink")
  - [Version-3.9](Version-3.9 "wikilink")
  - [Version-3.8](Version-3.8 "wikilink")
  - [Version-3.7](Version-3.7 "wikilink")
  - [Version-3.6](Version-3.6 "wikilink")
  - [Version-3.5](Version-3.5 "wikilink")
  - [Version-3.4](Version-3.4 "wikilink")
  - [Version-3.3](Version-3.3 "wikilink")
  - [Version-3.2](Version-3.2 "wikilink")
  - [Version-3.1](Version-3.1 "wikilink")
  - [Version-3.0](Version-3.0 "wikilink")

## Changes

### Release 3.7.0

Released on *Monday, January 30, 2006*.

  - The [Battery plugin](Plugin-Battery "wikilink") has been added. It collects information about laptop batteries..
  - The [MySQL plugin](Plugin-MySQL "wikilink") has been improved: It now writes two more RRD files, \`mysql\_qcache.rrd' and \`mysql\_threads.rrd'.
  - The [CPUFreq plugin](Plugin-CPUFreq "wikilink") now reads another file since the file it did read so far causes much overhead in the kernel. Also, you need root to read the old file, but not to read the new one.
  - The [HDDTemp plugin](Plugin-HDDTemp "wikilink") plugin can now be configured to connect to another address and/or port than *localhost*.
  - The [DF plugin](Plugin-DF "wikilink") now prefers *statvfs* over *statfs*.
  - The [network](Plugin-Network "wikilink") code has been rewritten. collectd now supports unicast and multicast, and IPv4 and IPv6. Also, the TTL of sent packages can be set in the configfile.

### Release 3.7.1

Released on *Saturday, February 04, 2006*.

  - The new [network](Plugin-Network "wikilink") code has been improved to build with older versions of *glibc*.
  - Fix in *libping* sets the ICMP sequence on outgoing packets. Thanks to *Tommie Gannert* for this patch.

### Release 3.7.2

Released on *Saturday, February 18, 2006*.

  - A simple bug in the [Battery plugin](Plugin-Battery "wikilink") has been fixed. It should now work with ACPI based batteries as well. Thanks to *Sebastian* for fixing this.
  - Fixing a bug that prevented *collectd* to be built without *librrd*. Thanks to *Werner Heuser* for reporting it.
