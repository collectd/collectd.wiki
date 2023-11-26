| **Name:**         | Table plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                              |
| **Callbacks:**    | config, init, read, shutdown                                                                      |
| **Status:**       | supported                                                                                         |
| **FirstVersion:** | [4.7](Version-4.7 "wikilink")                                                                     |
| **Copyright:**    | *2009* Sebastian Harl                                                                             |
| **License:**      | MIT License                                                                                       |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_table) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                    |

The **Table plugin** parses table-like structured plain text files. This allows to parse many files found under `/proc` on Linux systems.

## Synopsis

```
 <Plugin "table">
   &lt;Table "/proc/slabinfo"&gt;
     Instance "slabinfo"
     Separator " "
     <Result>
       Type gauge
       InstancePrefix "active_objs"
       InstancesFrom 0
       ValuesFrom 1
     </Result>
     <Result>
       Type gauge
       InstancePrefix "objperslab"
       InstancesFrom 0
       ValuesFrom 4
     </Result>
   &lt;/Table&gt;
 </Plugin>
```

## Example graph

![Plugin-table.png](Plugin-table.png "Plugin-table.png")

## Dependencies

  - *none*
