| **Name:**         | LVM plugin                                     |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | read                                           |
| **Status:**       | deprecated                                     |
| **FirstVersion:** | [5.4](Version-5.4 "wikilink")                  |
| **Copyright:**    | *2013* Chad Malfait                            |
| **License:**      | GPLv2                                          |
| **Manpage:**      | *n/a*                                          |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The **LVM plugin** collects the size of *logical volumes* (LV) and free space inside a *volume group* (VG) from Linux' *Logical Volume Manager* (LVM).

NOTE: This plugin was removed in [5.11](Version-5.11 "wikilink")

## Example graph

Example from Grafana 5.1.x with graphite data source; white theme.

![Collectd.lvm.example.1.png](Collectd.lvm.example.1.png "Collectd.lvm.example.1.png") ![Collectd.lvm.example.2.png](Collectd.lvm.example.2.png "Collectd.lvm.example.2.png")

![Collectd.lvm.example.3.png](Collectd.lvm.example.3.png "Collectd.lvm.example.3.png")

## Dependencies

  - *lvm2app* library
