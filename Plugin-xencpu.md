| **Name:**         | xencpu plugin                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                               |
| **Callbacks:**    | init, read, shutdown                                                                               |
| **Status:**       | supported                                                                                          |
| **FirstVersion:** | [5.6](Version-5.6 "wikilink")                                                                      |
| **Copyright:**    | *2016* Pavel Rochnyak, *2016* Florian octo Forster                                                 |
| **License:**      | GPLv2                                                                                              |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_xencpu) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                     |

The **xencpu plugin** uses the API from [libxen](https://www.xenproject.org/) to gather statistics about hardware CPU load for machine running Xen. Load is calculated from CPU 'idle time' value, provided by hypervisor. Result is reported using the "percent" type, for each CPU (core).

This plugin doesn't have any options (yet).

## Example graphs

![Example graphs of the *libvirt* plugin.](Xencpu-example.png "Example graphs of the libvirt plugin.")

## Dependencies

  - [libxen](https://www.xenproject.org/)
