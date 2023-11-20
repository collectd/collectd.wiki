| **Name:**         | UnixSock plugin                                                                                                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type:**         | other                                                                                                                                                                                              |
| **Callbacks:**    | config, init, shutdown                                                                                                                                                                             |
| **Status:**       | supported                                                                                                                                                                                          |
| **FirstVersion:** | [4.0](Version-4.0 "wikilink")                                                                                                                                                                      |
| **Copyright:**    | *2007–2008* Florian octo Forster                                                                                                                                                                   |
| **License:**      | MIT License                                                                                                                                                                                        |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_unixsock), [collectd-unixsock(5)](http://collectd.org/documentation/manpages/collectd-unixsock.5.shtml) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                                                                                                                     |

The **UnixSock plugin** opens a UNIX domain socket and accepts connections. Using this socket one can send commands to the daemon and receive information. The protocol used is documented in the [collectd-unixsock(5)](http://collectd.org/documentation/manpages/collectd-unixsock.5.shtml) manual page and in the [Plain-text-protocol](Plain-text-protocol "wikilink") wiki page.

This plugin is a *generic plugin*, i.e. it cannot work without configuration, because there is no reasonable default behavior. Please read [the *Plugin unixsock* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_unixsock) of the *collectd.conf(5)* manual page for an in-depth description of the plugin's configuration.

## Synopsis

```
 LoadPlugin unixsock
 # ...
 <Plugin unixsock>
   SocketFile "/path/to/socket"
   SocketGroup "collectd"
   SocketPerms "0770"
   DeleteSocket true
 </Plugin>
```

## Dependencies

  - *none*

## Examples

`collectdctl listval # collectdctl is available since version 5.0.0`

```
 echo "PUTNOTIF severity=okay time=$(date +%s) message=hello" | \
   socat - UNIX-CLIENT:/path/to/socket
```

## See also

  - [Plain-text-protocol](Plain-text-protocol "wikilink")
