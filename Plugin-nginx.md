| **Name:**         | nginx plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                              |
| **Callbacks:**    | config, init, read                                                                                |
| **Status:**       | supported                                                                                         |
| **FirstVersion:** | [4.2](Version-4.2 "wikilink")                                                                     |
| **Copyright:**    | *2006–2010* [Florian Forster](https://github.com/octo/), *2008* Sebastian Harl                    |
| **License:**      | MIT License                                                                                       |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_nginx) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                    |

The **nginx plugin** connects to [nginx](http://nginx.net/) (pronounced “engine x”), an HTTP and mail (reverse) proxy server. It collects the number of requests handled by the nginx daemon since startup and the number of current connections by connection state (reading, writing, …).

## Synopsis

```
 <Plugin "nginx">
   <nowiki>URL "https://localhost:8433"</nowiki>
   User "stats"
   Password "uleePi4A"
 </Plugin>
```

## Example graphs

![Nginx-connections-and-requests.png](Nginx-connections-and-requests.png "Nginx-connections-and-requests.png")

## Dependencies

  - [libcurl](http://curl.haxx.se/libcurl/)
