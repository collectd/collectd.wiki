| **Name:**         | Load plugin                                               |
| ----------------- | --------------------------------------------------------- |
| **Type:**         | read                                                      |
| **Callbacks:**    | read                                                      |
| **Status:**       | supported                                                 |
| **FirstVersion:** | [1.0](Version-1.0 "wikilink")                             |
| **Copyright:**    | *2005–2008* Florian octo Forster, *2009* Manuel Sanmartin |
| **License:**      | GPLv2                                                     |
| **Manpage:**      | *n/a*                                                     |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")            |

The **Load plugin** collects the system load. These numbers give a rough overview over the utilization of a machine, though their meaning is mostly overrated.

The *system load* is defined as the number of runnable tasks in the run-queue and is provided by many operating systems as a one, five or fifteen minute average.

## Example graph

![Plugin-load.png](Plugin-load.png "Plugin-load.png")

## Dependencies

  - Most UNIXes
      - `getloadavg(3)`
  - Linux (alternatively)
      - `/proc`-file system
  - AIX
      - *libperfstat(3)*
  - Other
      - [libstatgrab](http://www.i-scream.org/libstatgrab/)
