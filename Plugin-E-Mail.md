| **Name:**         | E-Mail plugin                                                                                                                                                                             |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                                                                                                      |
| **Callbacks:**    | config, init, read, shutdown                                                                                                                                                              |
| **Status:**       | deprecated                                                                                                                                                                                |
| **FirstVersion:** | [3.11](Version-3.11 "wikilink")                                                                                                                                                           |
| **Copyright:**    | *2006–2008* Sebastian Harl                                                                                                                                                                |
| **License:**      | GPLv2                                                                                                                                                                                     |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_email), [collectd-email(5)](http://collectd.org/documentation/manpages/collectd-email.5.shtml) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                                                                                                            |

The **E-Mail plugin** opens a UNIX domain socket and starts accepting connections on that socket. Clients can connect to this socket and submit statistics about email messages. A sample plugin for [SpamAssassin](http://spamassassin.apache.org/) can be found in `contrib/SpamAssassin/`.

Use of this plugin is <strong>deprecated</strong>. If you want to submit statistics to the daemon, for example about email messages, please use the [UnixSock](Plugin-UnixSock "wikilink") plugin instead.

Unfortunately most *mail transfer agents* (MTAs, also often inaccurately called "mail servers") do not offer an interface to get some statistics out of them. You can, however, use the [Tail](Plugin-Tail "wikilink") plugin to get statistics such as "number of rejected mails per second" out of the log files. Other information, such as the current queue length, may be acquired by the [FileCount](Plugin-FileCount "wikilink") plugin.

## Synopsis

```
 <Plugin email>
   SocketFile "/var/run/collectd-email"
   SocketGroup "mail"
   SocketPerms 660
   MaxConns 4
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *none*

## See also

  - [SpamAssassin](http://spamassassin.apache.org/)
  - [UnixSock plugin](Plugin-UnixSock "wikilink")
