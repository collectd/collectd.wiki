| **Name:**         | Memory plugin                                  |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | init, read                                     |
| **Status:**       | supported                                      |
| **FirstVersion:** | [4.7](Version-4.7 "wikilink")                  |
| **Copyright:**    | *2009* Marco Chiappero                         |
| **License:**      | GPLv2                                          |
| **Manpage:**      | *n/a*                                          |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The **Uptime plugin** keeps track of the system uptime, providing informations such as the average running time or the maximum reached uptime over a certain period of time. It can be useful especially on Linux based routers/firewalls.

## Example graphs

![Uptime.png](Uptime.png "Uptime.png")

## Dependencies

  - Linux
      - `/proc`-file system
  - Solaris
      - `libkstat(3KSTAT)`
  - \*BSD / OS X
      - `sysctl(3)`
