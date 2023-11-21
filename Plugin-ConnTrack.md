| **Name:**         | ConnTrack plugin                               |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | read                                           |
| **Status:**       | supported                                      |
| **FirstVersion:** | [4.7](Version-4.7 "wikilink")                  |
| **Copyright:**    | *2009* Tomasz Pala                             |
| **License:**      | GPLv2                                          |
| **Manpage:**      | *n/a*                                          |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The **ConnTrack plugin** tracks the number of entries in Linux's connection tracking table.

In order to do *stateful packet inspection* (SPI), the Linux packet filter *IP-Tables* keeps track of established connections in the *connection tracking table*. This allows packets belonging to an established connection to be accepted quickly and only new connections will go through the entire firewalling logic.

## Example graphs

![conntrack.png](conntrack.png "conntrack.png")

## Dependencies

  - Linux
      - `/proc`-file system
