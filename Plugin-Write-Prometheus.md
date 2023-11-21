| **Name:**         | Write Prometheus plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------ |
| **Type:**         | write                                                                                                        |
| **Callbacks:**    | config, init, write, shutdown                                                                                |
| **Status:**       | supported                                                                                                    |
| **FirstVersion:** | [5.7](Version-5.7 "wikilink")                                                                                |
| **Copyright:**    | *2016* Florian octo Forster                                                                                  |
| **License:**      | MIT License                                                                                                  |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_write_prometheus) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                               |

The **Write Prometheus plugin** starts an internal webserver on port `9103` (configurable) and accepts scrape requests from *Prometheus*, an open-source monitoring system. This plugin is similar in scope to the *collectd\_exporter* written by the Prometheus team and uses the same naming schema so it can be used as a drop-in alternative.

## Synopsis

```
 LoadPlugin write_prometheus

 <Plugin "write_prometheus">
   Port "9103"
 </Plugin>
```

## Dependencies

  - [protobuf-c](https://github.com/protobuf-c/protobuf-c)
  - [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/)

## See also

  - [Prometheus homepage](https://prometheus.io/)
  - [collectd\_exporter](https://github.com/prometheus/collectd_exporter/)
