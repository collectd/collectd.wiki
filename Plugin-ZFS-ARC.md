| **Name:**         | ZFS ARC plugin                                 |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | init, read                                     |
| **Status:**       | supported                                      |
| **FirstVersion:** | [4.8](Version-4.8 "wikilink")                  |
| **Copyright:**    | *2009* Anthony Dewhurst                        |
| **License:**      | GPLv2                                          |
| **Manpage:**      | *n/a*                                          |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The **ZFS ARC plugin** collects information about the *Adaptive Replacement Cache* (ARC) of the *Zeta File-System* (ZFS). It reports information such as the cache size, the various hits and misses (also as a ratio) and the transferred data.

## Example graph

![Plugin-zfs-arc-hits.png](Plugin-zfs-arc-hits.png "Plugin-zfs-arc-hits.png")

## Dependencies

  - *kstat(3)* (Solaris)
