| **Name:**         | RouterOS plugin                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                 |
| **Callbacks:**    | config, read                                                                                         |
| **Status:**       | supported                                                                                            |
| **FirstVersion:** | [4.9](Version-4.9 "wikilink")                                                                        |
| **Copyright:**    | *2009–2010* [Florian Forster](https://github.com/octo/)                                              |
| **License:**      | MIT License                                                                                          |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_routeros) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                       |

The **RouterOS plugin** connects to a device running *RouterOS*, the Linux-based operating system for routers by *MikroTik*. The plugin uses *librouteros* to connect and reads information about the interfaces and wireless connections of the device. The configuration supports querying multiple routers.

This plugin is a *generic plugin*, i.e. it cannot work without configuration, because there is no reasonable default behavior. Please read [the *Plugin routeros* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_routeros) of the *collectd.conf(5)* manual page for an in-depth description of the plugin's configuration.

## Synopsis

```
 <Plugin "routeros">
   <Router>
     Host "router0.example.com"
     User "collectd"
     Password "secr3t"
   </Router>
   <Router>
     Host "router1.example.com"
     User "collectd"
     Password "5ecret"
   </Router>
 </Plugin>
```

## Example graph

![Plugin-routeros-bitrate.png](Plugin-routeros-bitrate.png "Plugin-routeros-bitrate.png") ![Plugin-routeros-signal-quality.png](Plugin-routeros-signal-quality.png "Plugin-routeros-signal-quality.png") ![Plugin-routeros-snr.png](Plugin-routeros-snr.png "Plugin-routeros-snr.png")

## Dependencies

  - [librouteros](http://verplant.org/librouteros/)

## See also

  - [MikroTik's homepage](http://www.mikrotik.com/)
  - [Page “MikroTik RouterOS”](http://wiki.mikrotik.com/wiki/MikroTik_RouterOS) in MikroTik's wiki
  - [Page “librouteros”](http://wiki.mikrotik.com/wiki/Librouteros) in MikroTik's wiki
  - [Announcement in the MikroTik forum](http://forum.mikrotik.com/viewtopic.php?f=2&t=37120)
