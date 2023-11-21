| **Name:**         | olsrd plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                              |
| **Callbacks:**    | config, read, shutdown                                                                            |
| **Status:**       | supported                                                                                         |
| **FirstVersion:** | [4.8](Version-4.8 "wikilink")                                                                     |
| **Copyright:**    | *2009* [Florian Forster](https://github.com/octo/)                                                |
| **License:**      | MIT License                                                                                       |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_olsrd) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                    |

The **olsrd plugin** reads information about meshed networks from the *txtinfo* plugin of the *Optimized Link State Routing daemon* (olsrd).

## Synopsis

```
 <Plugin olsrd>
   Host "127.0.0.1"
   Port "2006"
   CollectLinks "Detail"
   CollectRoutes "Summary"
   CollectTopology "Summary"
 </Plugin>
```

## Example graph

![Plugin-olsrd-signal-quality.png](Plugin-olsrd-signal-quality.png "Plugin-olsrd-signal-quality.png")

<div>

Signal quality of a wireless network link between two mesh network routers.

</div>

## Dependencies

  - *none*

## See also

  - <http://www.olsr.org/>
