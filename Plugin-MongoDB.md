| **Name:**         | MongoDB plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                |
| **Callbacks:**    | config, init, read, shutdown                                                                        |
| **Status:**       | in development                                                                                      |
| **FirstVersion:** | [5.1](Version-5.1 "wikilink")                                                                       |
| **Copyright:**    | *2010* Ryan Cox                                                                                     |
| **License:**      | GPLv2                                                                                               |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_mongodb) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

The **MongoDB plugin** connects to *MongoDB*, a schema-less "NoSQL" database, and queries statistics about connections, operations, indexes, memory and so on.

This plugin is in development. The code currently lives at [`octo/collectd/rc/mongodb`](http://github.com/octo/collectd/commits/rc/mongodb) on *Github*.

## Synopsis

```
 <Plugin "mongodb">
   Host     "localhost"
   Port     "27017"
   Database "admin"
   User     "collectd"
   Password "oquu9Zow"
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *libmongoc*
    <https://github.com/mongodb/mongo-c-driver>

## See also

  - [MongoDB project site](http://www.mongodb.org/)
  - [Write MongoDB plugin](Plugin-Write-MongoDB "wikilink")
  - [Redis plugin](Plugin-Redis "wikilink")
