| **Name:**         | VServer plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                |
| **Callbacks:**    | init, read                                                                                          |
| **Status:**       | supported                                                                                           |
| **FirstVersion:** | [3.9](Version-3.9 "wikilink")                                                                       |
| **Copyright:**    | *2006–2007* Sebastian Harl, *2007–2010* [Florian Forster](https://github.com/octo/)                 |
| **License:**      | MIT License                                                                                         |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_vserver) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

The **VServer plugin** collects information about the virtual servers running on a system, using [Linux-Vserver](http://linux-vserver.org/).

## Collected statistics

### Network traffic

There are no real interface counters returned by "vserver", but summaries by socket type. Namely, these are:

  - unix
  - inet
  - inet6
  - unspec
  - other

#### Example graph

![Plugin-vserver-inet-traffic.png](Plugin-vserver-inet-traffic.png "Plugin-vserver-inet-traffic.png")

### Thread count

Number of threads running within a guest.

#### Example graph

![Plugin-vserver-threads.png](Plugin-vserver-threads.png "Plugin-vserver-threads.png")

### Process count

Counts the number of processes associated with a certain VServer.

#### Example graph

![Plugin-vserver-processes.png](Plugin-vserver-processes.png "Plugin-vserver-processes.png")

### System load

System load of a guest. This is identical to the values collected by the [Load](Plugin-Load "wikilink") plugin, but representing a guest system, not the host system.

#### Example graph

![Plugin-vserver-load.png](Plugin-vserver-load.png "Plugin-vserver-load.png")

### Memory usage

Memory used by a VServer.

#### Example graph

![Plugin-vserver-memory.png](Plugin-vserver-memory.png "Plugin-vserver-memory.png")

## Dependencies

  - Linux
      - `/proc`-file system
      - [Linux VServer Kernel extensions](http://linux-vserver.org/)
