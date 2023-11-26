| **Name:**         | Ethstat plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                |
| **Callbacks:**    | read                                                                                                |
| **Status:**       | supported                                                                                           |
| **FirstVersion:** | [5.1](Version-5.1 "wikilink")                                                                       |
| **Copyright:**    | *2011* Cyril Feraudet , *2012* Florian "octo" Forster                                               |
| **License:**      | GPLv2                                                                                               |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_ethstat) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

The **Ethstat plugin** reads performance statistics directly from ethernet cards.

## Synopsis

```
 <Plugin "ethstat">
   Interface "eth0"
   Map "rx_csum_offload_errors" "if_rx_errors" checksum_offload"
   Map "multicast" "if_multicast"
   MappedOnly false
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*
