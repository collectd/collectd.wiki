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

### Release 3.8.0

Released on *Thursday, March 09, 2006*.

  - The [Ping plugin](Plugin-Ping "wikilink") no longer uses *libping* but a self written library named [liboping](http://verplant.org/liboping/). With this library it's possible to ping multiple IPv4 and IPv6 addresses and hostnames – in parallel.

### Release 3.8.1

Released on *Monday, March 13, 2006*.

  - Fixes for building *collectd* under FreeBSD, Mac OS X and Solaris.
  - Fixes in the Debian `postinst` and \`init.d' scripts.

### Release 3.8.2

Released on *Tuesday, March 14, 2006*.

  - [src/utils\_mount.c](https://github.com/collectd/collectd/blob/main/src/utils_mount.c) has been changed to not use the `MNTTAB` defined by the GNU libc, because it points to `/etc/fstab` rather than `/etc/mtab`.

### Release 3.8.3

Released on *Sunday, April 02, 2006*.

  - Applied a patch by *James Byers*: The [MySQL plugin](Plugin-MySQL "wikilink") was not working with *MySQL* 5.0.2 or later.

### Release 3.8.4

Released on *Sunday, April 09, 2006*.

  - Applied patch by *Vincent Stehlé* which improves the disk-name resolution in the [HDDTemp plugin](Plugin-HDDTemp "wikilink") for Linux systems.

### Release 3.8.5

Released on *Tuesday, May 09, 2006*.

  - Applied a patch to the *liboping* library. Due to a bug in the sequence checking the [Ping plugin](Plugin-Ping "wikilink") stopped working after approximately 7.6 days.
