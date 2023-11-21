| **Name:**         | LogFile plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | log                                                                                                 |
| **Callbacks:**    | config, log, notification                                                                           |
| **Status:**       | supported                                                                                           |
| **FirstVersion:** | [3.9](Version-3.9 "wikilink")                                                                       |
| **Copyright:**    | *2007* Sebastian Harl, *2007–2008* [Florian Forster](https://github.com/octo/)                      |
| **License:**      | MIT License                                                                                         |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_logfile) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

The **LogFile plugin** receives log messages from the daemon and writes them to a text file.

In order for other plugins to be able to report errors and warnings during initialization, the *LogFile* plugin should be loaded as one of the first plugins, if not as *the* first plugin. This means that its `LoadPlugin` line should be one of the first lines in the configuration file.

## Synopsis

```
 LoadPlugin "logfile"
 <Plugin "logfile">
   LogLevel "info"
   File "/var/log/collectd.log"
   Timestamp true
 </Plugin>
```

## Dependencies

  - *none*

## See also

  - [SysLog plugin](Plugin-SysLog "wikilink")
