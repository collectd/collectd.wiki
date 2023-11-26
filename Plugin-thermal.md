| **Name:**         | thermal plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                |
| **Callbacks:**    | config, init, read, shutdown                                                                        |
| **Status:**       | supported                                                                                           |
| **FirstVersion:** | [4.5](Version-4.5 "wikilink")                                                                       |
| **Copyright:**    | *2008* Michał Mirosław                                                                              |
| **License:**      | GPLv2                                                                                               |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_thermal) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

The **thermal plugin** reads ACPI thermal zone information from the `sysfs` or `procfs` file system, i. e. mostly system temperature information.

## Synopsis

```
 <Plugin "thermal">
   Device "foo0"
   IgnoreSelected false
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - Linux
