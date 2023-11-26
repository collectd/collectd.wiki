| **Name:**         | Memory plugin                                             |
| ----------------- | --------------------------------------------------------- |
| **Type:**         | read                                                      |
| **Callbacks:**    | init, read                                                |
| **Status:**       | supported                                                 |
| **FirstVersion:** | [1.0](Version-1.0 "wikilink")                             |
| **Copyright:**    | *2005–2008* Florian octo Forster, *2009* Manuel Sanmartin |
| **License:**      | GPLv2                                                     |
| **Manpage:**      | *n/a*                                                     |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")            |

## Description

The **Memory plugin** collects physical memory utilization.

The values are reported by their use by the operating system. Under Linux, the categories are:

  - Used
  - Buffered
  - Cached
  - Free

*Free memory* is memory you paid for, that's using power and that doesn't do anything useful. It is normal that the operating system puts that memory to use, for example by caching files it has accessed (reported as *Cached* under Linux).

Virtual memory statistics can be collected with the [vmem plugin](Plugin-vmem "wikilink") under Linux.

## Example graph

![Plugin-memory.png](Plugin-memory.png "Plugin-memory.png")

## Dependencies

  - Linux
      - `/proc`-file system
  - Solaris
      - `libkstat(3KSTAT)`
  - AIX
      - *libperfstat(3)*

## See also

  - [Memory plugin](https://ssc-serv.com/memory.shtml) of [SSC-Serv](SSC-Serv "wikilink").
