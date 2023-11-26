| **Name:**         | Protocols plugin                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                  |
| **Callbacks:**    | config, read                                                                                          |
| **Status:**       | supported                                                                                             |
| **FirstVersion:** | [4.7](Version-4.7 "wikilink")                                                                         |
| **Copyright:**    | *2009–2010* [Florian Forster](https://github.com/octo/)                                               |
| **License:**      | MIT License                                                                                           |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_protocols) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                        |

The **Protocols plugin** collects information about the network protocols supported by the system, for example *Internet Protocol* (IP) and *Transmission Control Protocol* (TCP). Currently the plugin is only available under Linux and reads its information from the following two files in the `/proc` file-system:

  - `/proc/net/snmp`
  - `/proc/net/netstat`

Because the available information is usually far too much to be useful, the interesting values can be selected using the configuration file.

## Synopsis

```
 <Plugin "protocols">
   Value "Icmp:InDestUnreachs"
   Value "/^Icmp:.*Echo/"
   IgnoreSelected false
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - Linux
      - `/proc`-file system
