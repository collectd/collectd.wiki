| **Name:**         | memcachec plugin                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                  |
| **Callbacks:**    | config, init, read, shutdown                                                                          |
| **Status:**       | supported                                                                                             |
| **FirstVersion:** | [4.7](Version-4.7 "wikilink")                                                                         |
| **Copyright:**    | *2009* Doug MacEachern, *2006–2009* Florian octo Forster                                              |
| **License:**      | GPLv2                                                                                                 |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_memcachec) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                        |

The **memcachec plugin** connects to a *memcached* server, queries one or more given *pages* and parses the returned data according to user specification. The *matches* used are similar to the matches used in the [cURL](Plugin-cURL "wikilink") and [Tail](Plugin-Tail "wikilink") plugins.

## Synopsis

```
 <Plugin "memcachec">
   <Page "plugin_instance">
     Server "localhost"
     Key "page_key"
     <Match>
       Regex "(\\d+) bytes sent"
       DSType CounterAdd
       Type "ipt_octets"
       Instance "type_instance"
     </Match>
   </Page>
 </Plugin>
```

## Example graph

*None yet. Add one now\!*

## Dependencies

  - The [memcached library](http://tangent.org/552/libmemcached.html) *(libmemcached)*

## See also

  - [memcached plugin](Plugin-memcached "wikilink")
