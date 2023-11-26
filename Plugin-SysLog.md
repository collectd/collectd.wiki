| **Name:**         | Syslog plugin                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **Type:**         | log                                                                                                |
| **Callbacks:**    | config, log, shutdown                                                                              |
| **Status:**       | supported                                                                                          |
| **FirstVersion:** | [1.2](Version-1.2 "wikilink")                                                                      |
| **Copyright:**    | *2007* [Florian Forster](https://github.com/octo/)                                                 |
| **License:**      | MIT License                                                                                        |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_syslog) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                     |

The **SysLog plugin** receives log messages from the daemon and dispatches them to *syslog(3)*. At version 5.1 and later, the Syslog plugin can also act as a consumer of [Notifications](Notifications-and-thresholds "wikilink") if the *NotifyLevel* option is provided.

Currently, using `LogLevel "debug"` is only valid if the collectd sources are built with `-DCOLLECT_DEBUG` at compilation time.

## Synopsis

```
 <Plugin "syslog">
   LogLevel "info"
   NotifyLevel "OKAY"
 </Plugin>
```

## Dependencies

  - *syslog(3)*

## See also

  - [LogFile plugin](Plugin-LogFile "wikilink")
