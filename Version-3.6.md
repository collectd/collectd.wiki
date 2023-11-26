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

### Release 3.6.0

Released on *Tuesday, January 17, 2006*.

  - A config file has been added. This allows for loading only specific plugins.
  - A [DF plugin](Plugin-DF "wikilink") has been added.
  - A [MySQL plugin](Plugin-MySQL "wikilink") has been added.
  - The [Ping plugin](Plugin-Ping "wikilink") doesn't entirely give up hope when a socket error occurred, but will back of and increase the intervals between tries.

### Release 3.6.1

Released on *Friday, January 20, 2006*.

  - Due to a bug in [configure.in](https://github.com/collectd/collectd/blob/main/configure.in) all modules and the binary were linked against *libmysqlclient*. This issue is solved by this release.

### Release 3.6.2

Released on *Tuesday, January 24, 2006*.

  - Due to a bug in the configfile handling collectd wouldn't start in client mode. This released fixes this.
