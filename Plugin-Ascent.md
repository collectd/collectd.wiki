| **Name:**         | Ascent plugin                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                               |
| **Callbacks:**    | config, init, read                                                                                 |
| **Status:**       | supported                                                                                          |
| **FirstVersion:** | [4.4](Version-4.4 "wikilink")                                                                      |
| **Copyright:**    | *2008* [Florian Forster](https://github.com/octo/)                                                 |
| **License:**      | MIT License                                                                                        |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_ascent) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                     |

The **Ascent plugin** reads and parses the statistics page of *Ascent*, a free and open-source server software for the game *World of Warcraft* by *Blizzard Entertainment*.

## Synopsis

```
 <Plugin "ascent">
   URL <nowiki>"http://localhost/ascent/status/"</nowiki>
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *libcurl*
  - *libxml2*
