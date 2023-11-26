| **Name:**         | gmond plugin                                       |
| ----------------- | -------------------------------------------------- |
| **Type:**         | other                                              |
| **Callbacks:**    | config, init, shutdown                             |
| **Status:**       | supported                                          |
| **FirstVersion:** | [4.7](Version-4.7 "wikilink")                      |
| **Copyright:**    | *2009* [Florian Forster](https://github.com/octo/) |
| **License:**      | MIT License                                        |
| **Manpage:**      | *collectd.conf(5)*                                 |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")     |

The **gmond plugin** subscribes to a [Multicast group](http://en.wikipedia.org/wiki/Multicast) to receive data from *gmond*, the client daemon of the [Ganglia](http://ganglia.info/) project. These values are mapped to types known to *collectd* and submitted to the system.

### Built-in mappings

To map data collected by *Ganglia* to *collectd's* “types”, some additional information is necessary. You can specify this information in the configuration file, but for some common data the appropriate information is already built-in. The Ganglia *metrics* that are understood without configuration are:

  - System load
    load\_one, load\_five, load\_fifteen
  - CPU usage
    cpu\_user, cpu\_system, cpu\_idle, cpu\_nice, cpu\_wio
  - Memory usage
    mem\_free, mem\_shared, mem\_buffers, mem\_cached, mem\_total
  - Network traffic (octets)
    bytes\_in, bytes\_out
  - Network traffic (packets)
    pkts\_in, pkts\_out

## Synopsis

```
 <Plugin "gmond">
   MCReceiveFrom "239.2.11.71" "8649"
   <Metric "swap_total">
     Type "swap"
     TypeInstance "total"
     DataSource "value"
   </Metric>
   <Metric "swap_free">
     Type "swap"
     TypeInstance "free"
     DataSource "value"
   </Metric>
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *libganglia*
