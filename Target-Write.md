| **Name:**         | Write target                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| **Type:**         | target                                                                                                 |
| **Status:**       | supported                                                                                              |
| **FirstVersion:** | [4.6](Version-4.6 "wikilink")                                                                          |
| **Copyright:**    | *2008–2010* Florian octo Forster                                                                       |
| **License:**      | GPLv2                                                                                                  |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#available_targets) |
| See also:         | [List of Targets](Table-of-Targets "wikilink")                                                         |

The **Write target** is a built-in target of *collectd's* [filter subsystem](Chains "wikilink"). It is used to send [value-lists](value-list "wikilink") to one or all write plugins, for example the [RRDtool plugin](Plugin-RRDtool "wikilink").

## Synopsis

```
 <Target "write">
   Plugin "rrdtool"
 </Target>
```

## Common info messages

  - Filter subsystem: Built-in target \<code\>write\</code\>: Dispatching value to all write plugins failed with status 2.
    The function `plugin_write`, which is used to actually send the [value-lists](value-list "wikilink") to the appropriate plugins, returned the status `ENOENT` which, on many (GNU libc based) systems, has the numeric value 2.
    This info message most likely means that you forgot to load a write plugin. Load the [RRDtool plugin](Plugin-RRDtool "wikilink"), configure the [Network plugin](Plugin-Network "wikilink") to send values (→ [howto](Networking-introduction "wikilink")) or pick any other plugin registering a [write-callback](write-callback "wikilink").
    This error code is also returned if the [`data-set-t`](data-set-t "wikilink") cannot be found. This is *very* unlikely though because this is checked earlier in the processing.

## See also

  - [Chains](Chains "wikilink")
