| **Name:**         | Notify Desktop plugin                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| **Type:**         | notification                                                                                               |
| **Callbacks:**    | config, init, notification, shutdown                                                                       |
| **Status:**       | supported                                                                                                  |
| **FirstVersion:** | [4.5](Version-4.5 "wikilink")                                                                              |
| **Copyright:**    | *2008* Sebastian Harl                                                                                      |
| **License:**      | MIT License                                                                                                |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_notify_desktop) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                             |

The **Notify Desktop plugin** uses *libnotify* to display notifications to the user via the *desktop notification* specification, i. e. on an X display.

## Synopsis

```
 <Plugin "notify_desktop">
   FailureTimeout 10000
 </Plugin>
```

## Dependencies

  - [libnotify](http://www.galago-project.org/)
