| **Name:**         | connectivity plugin                            |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | init, config, read, shutdown                   |
| **Status:**       | supported                                      |
| **FirstVersion:** | [5.10](Version-5.10 "wikilink")                |
| **Copyright:**    | Red Hat, Andrew Bays, Aneesh Puttur,           |
| **License:**      | MIT License                                    |
| **Manpage:**      |                                                |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The connectivity plugin monitors network interface up/down status via netlink library.

The *connectivity plugin* queries interface status using netlink (man 7 netlink) which provides information about network interfaces via the NETLINK\_ROUTE family (man 7 rtnetlink). The plugin translates the value it receives to collectd's internal format and, depending on the write plugins you have loaded, it may be written to disk or submitted to another instance. The plugin listens to interfaces enumerated within the plugin configuration (see below). If no interfaces are listed, then the default is for all interfaces to be monitored.

## Synopsis

  -
    *→ See: [Plugin-connectivity-Config](Plugin-connectivity-Config "wikilink")*

<!-- end list -->

```

 <Plugin connectivity>
   Interface eth0
 </Plugin>
```

### Parameters

#### Interface <interface_name>

interface(s) to monitor connect to.

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - libmnl
  - libyajl

## History

  - [5.10](Version-5.10 "wikilink"): Plugin added

## See also

  - [Implementation details from OPNFV](https://wiki.opnfv.org/display/fastpath/Connectivity)
