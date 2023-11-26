| **Name:**         | TokyoTyrant plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                    |
| **Callbacks:**    | config, read, shutdown                                                                                  |
| **Status:**       | supported                                                                                               |
| **FirstVersion:** | [4.8](Version-4.8 "wikilink")                                                                           |
| **Copyright:**    | *2009* Paul Sadauskas                                                                                   |
| **License:**      | GPLv2                                                                                                   |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_tokyotyrant) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                          |

The **TokyoTyrant plugin** reads the number of records and file size from a running *Tokyo Tyrant* server.

## Synopsis

```
 LoadPlugin "tokyotyrant"
 <Plugin "tokyotyrant">
   Host "localhost"
   Port "1978"
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - [Tokyo Cabinet](http://tokyocabinet.sourceforge.net/)
  - [Tokyo Tyrant](http://tokyocabinet.sourceforge.net/tyrantdoc/)
