| **Name:**         | NFS plugin                                                |
| ----------------- | --------------------------------------------------------- |
| **Type:**         | read                                                      |
| **Callbacks:**    | read                                                      |
| **Status:**       | supported                                                 |
| **FirstVersion:** | [3.3](Version-3.3 "wikilink")                             |
| **Copyright:**    | *2005–2006* Jason Pepas, *2005–2007* Florian octo Forster |
| **License:**      | GPLv2                                                     |
| **Manpage:**      | *n/a*                                                     |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")            |

The **NFS plugin** collects information about the usage of the Network File System (NFS), version 2, 3 and 4. It counts the number of procedure calls for each procedure, grouped by version and whether the system runs as server or client. NFS version 4 is supported since collectd version 5.5.0.

## Example graph

![Plugin-nfs-procedures.png](Plugin-nfs-procedures.png "Plugin-nfs-procedures.png")

## Dependencies

  - Linux
