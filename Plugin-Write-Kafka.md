| **Name:**         | Write Kafka plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| **Type:**         | write                                                                                                   |
| **Callbacks:**    | config, write                                                                                           |
| **Status:**       | supported                                                                                               |
| **FirstVersion:** | [5.5](Version-5.5 "wikilink")                                                                           |
| **Copyright:**    | *2014* Pierre-Yves Ritschard                                                                            |
| **License:**      | MIT License                                                                                             |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_write_kafka) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                          |

The **Write Kafka plugin** sends metrics to *Apache Kafka*, a distributed message bus.

The data sent can be formatted in three different ways:

  - [PUTVAL](Plain-text-protocol "wikilink") commands, one line per metric.
  - *collectd's* standard [JSON](JSON "wikilink") format.
  - [Graphite](Plugin-Write-Graphite "wikilink")'s ASCII format.

## Synopsis

```
 LoadPlugin "write_kafka"
 <Plugin write_kafka>
   Property "metadata.broker.list" "localhost:9092"
   <Topic "mytopic">
     Format JSON
   </Topic>
 </Plugin>
```

This will register a write callback with the name `write_kafka/mytopic`.

## Dependencies

  - librdkafka
  - pthread
  - zlib

## See also

  - [Kafka website](http://kafka.apache.org/)
