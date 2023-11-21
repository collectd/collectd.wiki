| **Name:**         | Network plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | read, write                                                                                         |
| **Callbacks:**    | config, flush, init, notification, shutdown, write | Status=supported                               |
| **Status:**       |                                                                                                     |
| **FirstVersion:** | [3.0](Version-3.0 "wikilink")                                                                       |
| **Copyright:**    | *2005–2009* Florian Forster, *2009* Aman Gupta                                                      |
| **License:**      | LGPLv2.1                                                                                            |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_network) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

  -
    *This plugin communicates with other instances of collectd. For network related statistics see the [Interface](Plugin-Interface "wikilink"), [IP-Tables](Plugin-IPTables "wikilink"), [Netlink](Plugin-Netlink "wikilink"), [Protocols](Plugin-Protocols "wikilink"), and [Wireless](Plugin-Wireless "wikilink") plugins.*

## Description

The **Network plugin** can send values *to* other instances and receive values *from* from other instances. Which action is taken depends on the configuration. The configuration options are documented in [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_network), a detailed step by step introduction with many examples is *[Networking-introduction](Networking-introduction "wikilink")*, and if you run into problems, see *[Troubleshooting](Troubleshooting "wikilink")*.

Starting with [version-4.7](version-4.7 "wikilink") the *Network plugin* provides the possibility to sign or encrypt the network traffic. For this functionality, *libgcrypt* is required. A *Hashed Message Authentication Code* (HMAC-SHA-256) is used to sign the traffic. When encrypting, the *Advanced Encryption Standard* (AES-256-OFB) is used.

For some documentation on the protocol used, please visit *[Binary-protocol](Binary-protocol "wikilink")*.

## Synopsis

```
 # Client
 <Plugin "network">
   Server "ff18::efc0:4a42"
 </Plugin>

 # Server
 <Plugin "network">
  Listen "ff18::efc0:4a42"
 </Plugin>
```

## Dependencies

  - [libgcrypt](http://www.gnupg.org/) *(optional)*

## See also

  - [Troubleshooting](Troubleshooting "wikilink") the client/server setup
  - [Binary-protocol](Binary-protocol "wikilink")
