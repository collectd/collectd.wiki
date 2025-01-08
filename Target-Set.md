| **Name:**         | Set target                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| **Type:**         | target                                                                                                 |
| **Status:**       | supported                                                                                              |
| **FirstVersion:** | [4.6](Version-4.6 "wikilink")                                                                          |
| **Copyright:**    | *2008* Florian octo Forster                                                                            |
| **License:**      | GPLv2                                                                                                  |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#available_targets) |
| See also:         | [List of Targets](Table-of-Targets "wikilink")                                                         |

## Description

The **Set target** sets or re-sets parts of an [identifier](Naming-schema#identifier "wikilink").

## Synopsis

```
 <Target "set">
   PluginInstance "coretemp"
   TypeInstance "core3"
 </Target>
```

To "drop" the [plugin](plugin-instance "wikilink") or [type-instance](type-instance "wikilink") you can set the field to an empty string. Please note that the *Host* and *Plugin* fields cannot be empty.

```
 <Target "set">
   Plugin "foobar"
   PluginInstance ""
 </Target>
```

## Dependencies

  - *none*
