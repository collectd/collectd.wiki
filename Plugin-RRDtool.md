| **Name:**         | RRDtool plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | write                                                                                               |
| **Callbacks:**    | config, flush, init, shutdown, write                                                                |
| **Status:**       | supported                                                                                           |
| **FirstVersion:** | [1.0](Version-1.0 "wikilink")                                                                       |
| **Copyright:**    | *2005–2009* Florian octo Forster, *2008–2009* Sebastian Harl, *2009* Mariusz Gronczewski            |
| **License:**      | GPLv2                                                                                               |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_rrdtool) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

## Description

The *RRDtool* plugin writes values to RRD-files using [librrd](http://oss.oetiker.ch/rrdtool/). In-depth information about the plugin is provided by the page [Inside-the-RRDtool-plugin](Inside-the-RRDtool-plugin "wikilink").

Please read [the *Plugin rrdtool* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_rrdtool) of the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml) manual page for an in-depth description of the plugin's configuration.

## Synopsis

```
 <Plugin "rrdtool">
   DataDir "/var/lib/collectd/rrd"
   CacheFlush 120
   WritesPerSecond 50
 </Plugin>
```

## File layout

- **collectd 5:** `<DataDir>/<host>/<plugin>[-<plugin_instance>]/<type>[-<type_instance>].rrd` (one or more data sources per RRD file, matching `types.db`).
- **collectd 6:** `<DataDir>/<metric_family_name>/<resource_values>/<label_values>.rrd` (one data source per RRD file, named after the metric family, with type `COUNTER` or `GAUGE`).

## See also

  - [Inside-the-RRDtool-plugin](Inside-the-RRDtool-plugin "wikilink")
  - [RRDCacheD plugin](Plugin-RRDCacheD "wikilink")

## Dependencies

  - [librrd](http://oss.oetiker.ch/rrdtool/)
