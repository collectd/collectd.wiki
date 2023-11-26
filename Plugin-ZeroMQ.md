| **Name:**         | ZeroMQ plugin                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **Type:**         | read, write                                                                                        |
| **Callbacks:**    | config, init, notification, shutdown, write                                                        |
| **Status:**       | in development                                                                                     |
| **FirstVersion:** | [5.1](Version-5.1 "wikilink")                                                                      |
| **Copyright:**    | *2005–2010* [Florian Forster](https://github.com/octo/), *2009* Aman Gupta, *2010* Julien Ammous   |
| **License:**      | GPLv2                                                                                              |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_zeromq) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                     |

The **ZeroMQ plugin** transmits or receives values collected by *collectd* via the *ØMQ* *(Zero Message Queue)* messaging library. The data is encoded in the [binary-protocol](binary-protocol "wikilink") used by the [Network plugin](Plugin-Network "wikilink"), too. Depending on its configuration, the *ZeroMQ plugin* can operate in a number of messaging modes.

Currently, the plugin can be configured to use the *PUSH*, *PULL*, *PUBLISH*, and *SUBSCRIBE* patterns.

## Synopsis

```
 <Plugin "zeromq">
   <Socket Publish>
     Endpoint "tcp://localhost:6666"
   </Socket>
   <Socket Subscribe>
     Endpoint "tcp://eth0:6666"
     Endpoint "tcp://collectd.example.com:6666"
   </Socket>
 </Plugin>
```

## Example Graph

*None yet. Add one now\!*

## Dependencies

  - *libzmq*, ØMQ C bindings
    <http://www.zeromq.org/bindings:c>

## See also

  - [Official ØMQ website](http://www.zeromq.org/)
  - [AMQP plugin](Plugin-AMQP "wikilink")
  - [Network plugin](Plugin-Network "wikilink")
  - [Collectd Listener that pushes the metrics onto zeromq pub/sub mechanism](https://github.com/jedi4ever/collectd-zmq)
