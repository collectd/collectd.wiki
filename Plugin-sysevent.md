| **Name:**         | sysevent plugin                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                 |
| **Callbacks:**    | init, config, read, shutdown                                                                         |
| **Status:**       | supported                                                                                            |
| **FirstVersion:** | [5.10](Version-5.10 "wikilink")                                                                      |
| **Copyright:**    | *2017 Red Hat*, *Andrew Bays* , *Aneesh Puttur*                                                      |
| **License:**      | MIT License                                                                                          |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_sysevent) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                       |

This plugin utilizes a network socket to listen for incoming rsyslog messages.

While running, two threads are used:

1.  The main read thread, to read semaphore-protected shared memory.
2.  A blocking listening thread that waits for rsyslog messages on a socket and writes them to shared memory (a ring buffer).

The listening thread waits for incoming messages and writes them into the ring buffer. All messages are stored. The read thread then wakes at plugin interval and steps through new messages in the ring buffer. What happens next depends on configuration and message content:

1.  The plugin will try to parse the whole message as JSON data. If the parsing succeeds, the plugin breaks the message into its constituent elements for filtering and dispatching.
2.  If any RegexFilters are configured, the "message" portion of the message must match at least one of these filters. The "message" portion is only available if JSON parsing succeeded in step 1. If JSON parsing failed, the whole of the message content is considered for filtering purposes.
3.  Using data available from the message (individual key/value pairs of data, if JSON parsing succeeded), a notification is constructed and dispatched.

## Synopsis

```
 <Plugin sysevent>
    Listen "192.168.0.2" "6666"
    BufferSize 1024
    BufferLength 10
    RegexFilter "regex"
  </Plugin>
```

### Parameters

| Option                | Description                                                                                                                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Listen *host* *port*  | Listen on this IP on this port for incoming rsyslog messages.                                                                                                                                    |
| BufferSize *length*   | Maximum allowed size for incoming rsyslog messages. Messages that exceed this number will be truncated to this size. Default is 4096 bytes.                                                      |
| BufferLength *length* | Maximum number of rsyslog events that can be stored in plugin's ring buffer. By default, this is set to 10. Once an event has been read, its location becomes available for storing a new event. |
| RegexFilter *regex*   | Enumerate a regex filter to apply to all incoming rsyslog messages. If a message matches this filter, it will be published.                                                                      |

## Example Graph

*None yet. Add one now\!*

## Dependencies

  - libjaql

## Caveats

## History

  - Plugin that monitors rsyslog for system events added in [5.10](Version-5.10 "wikilink").

## See also

  - [High level design doc](https://wiki.opnfv.org/display/fastpath/Sysevent)
  - Pull request: [#2624](https://github.com/collectd/collectd/issues/2624)
