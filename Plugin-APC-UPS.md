| **Name:**         | APC UPS plugin                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                              |
| **Callbacks:**    | config, read, shutdown                                                                                            |
| **Status:**       | supported                                                                                                         |
| **FirstVersion:** | [3.10](Version-3.10 "wikilink")                                                                                   |
| **Copyright:**    | *1996–1999* Andre M. Hedrick, *2000–2004* Kern Sibbald, *2006* Anthony Gialluca, *2006–2007* Florian octo Forster |
| **License:**      | GPLv2                                                                                                             |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_apcups)                |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                                    |

The **APC UPS plugin** connects to an instance of [Apcupsd](http://www.apcupsd.com/) to read various statistics about a connected *uninterruptible power supply* (UPS), such as voltage, load, etc.

## Synopsis

```
 <Plugin "apcups">
   Host "localhost"
   Port "3551"
 </Plugin>
```

## Example graphs

![percent-load.png](percent-load.png "percent-load.png")

![time-left.png](time-left.png "time-left.png")

![voltage-input.png](voltage-input.png "voltage-input.png")

## Dependencies

  - *None*

## See also

  - [NUT plugin](Plugin-NUT "wikilink")
