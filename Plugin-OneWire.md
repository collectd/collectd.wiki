| **Name:**         | OneWire plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                |
| **Callbacks:**    | config, init, read, shutdown                                                                        |
| **Status:**       | experimental                                                                                        |
| **FirstVersion:** | [4.5](Version-4.5 "wikilink")                                                                       |
| **Copyright:**    | *2008* Florian octo Forster                                                                         |
| **License:**      | GPLv2                                                                                               |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_onewire) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

The *experimental* **OneWire plugin** collects temperature information from sensors connected to the computer over the OneWire bus. It uses the [owfs](http://www.owfs.org/) library for communication.

The plugin can easily be extended to support other metrics than temperatures, too. Humidity and air pressure appear to be common uses for OneWire sensors. Due to a lack of such sensors, support has not yet been implemented.

## Synopsis

```
 <Plugin "onewire">
   Device "-s localhost:4304"
   Sensor "F10FCA000800"
   IgnoreSelected false
 </Plugin>
```

## Example graph

![Plugin-onewire.png](Plugin-onewire.png "Plugin-onewire.png")

## Dependencies

  - [libowfs](http://www.owfs.org/)
