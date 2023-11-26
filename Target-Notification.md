| **Name:**         | Notification target                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| **Type:**         | target                                                                                                 |
| **Status:**       | supported                                                                                              |
| **FirstVersion:** | [4.6](Version-4.6 "wikilink")                                                                          |
| **Copyright:**    | *2008* Florian octo Forster                                                                            |
| **License:**      | GPLv2                                                                                                  |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#available_targets) |
| See also:         | [List of Targets](Table-of-Targets "wikilink")                                                         |

## Description

The **Notification target** can be used to create a notification with arbitrary text.

## Synopsis

```
 <Target "notification">
   Message "Oops, the %{type_instance} temperature is currently %{ds:value}!"
   Severity "WARNING"
 </Target>
```

## Placeholders

The following placeholders will be replaced by their respective values in the <strong>Message</strong> option:

  - `%{host}`
  - `%{plugin}`
  - `%{plugin_instance}`
  - `%{type}`
  - `%{type_instance}`
  - `%{ds:`*`name`*`}`
    Will be replaced by the current *rate* of the data source *"name"*. Because counter values need to be transformed to rates, using this target in the *PreCache* chain may yield unexpected results.

## Dependencies

  - *none*
