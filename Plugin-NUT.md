| **Name:**         | NUT plugin                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                            |
| **Callbacks:**    | config, read, shutdown                                                                          |
| **Status:**       | supported                                                                                       |
| **FirstVersion:** | [4.0](Version-4.0 "wikilink")                                                                   |
| **Copyright:**    | *2007* [Florian Forster](https://github.com/octo/)                                              |
| **License:**      | MIT License                                                                                     |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_nut) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                  |

The **NUT plugin** collects uninterruptible power supply (UPS) statistics using the [Network UPS Tools](http://www.networkupstools.org/) (NUT). These statistics include basically everything NUT will give us, including voltages, currents, power, frequencies, load, and temperatures.

## Synopsis

```
 <Plugin "nut">
   UPS "upsname@localhost:12345"
 </Plugin>
```

## Example graphs

![Plugin-nut-load.png](Plugin-nut-load.png "Plugin-nut-load.png") ![Plugin-nut-temperature.png](Plugin-nut-temperature.png "Plugin-nut-temperature.png") ![Plugin-nut-voltage.png](Plugin-nut-voltage.png "Plugin-nut-voltage.png")

## Dependencies

  - [libupsclient](http://www.networkupstools.org/)

## See also

  - [APC UPS plugin](Plugin-APC-UPS "wikilink")
