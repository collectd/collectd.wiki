| **Name:**         | WPAR plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| **Type:**         | read                                                                                             |
| **Callbacks:**    | init, read                                                                                       |
| **Status:**       | in development                                                                                   |
| **FirstVersion:** | [5.1](Version-5.1 "wikilink")                                                                    |
| **Copyright:**    | *2010* Manuel Luis Sanmartín Rozada                                                              |
| **License:**      | GPLv2                                                                                            |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_wpar) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                   |

The **WPAR plugin** collects information from *workload partitions* *(WPARs)*, a operating system level virtualization technique of IBM AIX.

Currently, the plugin collectd the *system load*, *CPU utilization* and *memory usage* of each partition on the system *collectd* is running on.

## Example graph

*None yet. Add one now\!*

## Dependencies

  - *libperfstat(3)*

## See also

  - [LPAR plugin](Plugin-LPAR "wikilink")
  - [VServer plugin](Plugin-VServer "wikilink")
