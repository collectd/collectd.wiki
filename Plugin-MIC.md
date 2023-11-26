| **Name:**         | MIC plugin                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                            |
| **Callbacks:**    | config, init, read, shutdown                                                                    |
| **Status:**       | supported                                                                                       |
| **FirstVersion:** | [5.4](Version-5.4 "wikilink")                                                                   |
| **Copyright:**    | *2013* Battelle Memorial Institute                                                              |
| **License:**      | GPLv2                                                                                           |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_mic) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                  |

The **MIC plugin** collects statistics about Intel *Many Integrated Core* (MIC) systems. Metrics collected are CPU utilization, memory utilization, temperatures and power consumption.

## Synopsis

```
 <Plugin "mic">
   ShowCPU true
   ShowTemperatures true

   Temperature "die"
   Temperature "devmem"
   Temperature "fin"
   Temperature "fout"
 </Plugin>
```

## Example graph

*None yet. Add one now\!*

## Dependencies

  - MIC Access SDK
