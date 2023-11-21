| **Name:**         | exec-munin.px plugin                           |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | *n/a*                                          |
| **Status:**       | external                                       |
| **FirstVersion:** | *n/a*                                          |
| **Copyright:**    | *2007,2008* Florian Forster                    |
| **License:**      | GPLv2                                          |
| **Manpage:**      | *perldoc exec-munin.px*                        |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The **exec-munin.px plugin** allows to use plugins that were written for *Munin* with *collectd’s* [Exec plugin](Plugin-Exec "wikilink"). Since the data models of *Munin* and *collectd* are quite different rewriting the plugins should be preferred over using this transition layer. Having more than one [data-source](data-source "wikilink") for one [data-set](data-set "wikilink") doesn’t work with this script, for example.

This script is included in the source code distribution as [contrib/exec-munin.px](https://github.com/collectd/collectd/blob/main/contrib/exec-munin.px).

## Synopsis

  -
    *→ See: \[<https://github.com/collectd/collectd/blob/main/contrib/exec-munin.conf>* contrib/exec-munin.conf''\]

<!-- end list -->

```
 # /etc/exec-munin.conf
 AddType temperature temperature

 Interval 300

 Script /usr/share/munin/plugins/ipmisens2
 Script /usr/share/munin/plugins/munin-sensors.pl
```

```
 LoadPlugin exec
 <Plugin exec>
   # userid plugin-executable plugin-args
   Exec "collectd" "/opt/collectd/bin/exec-munin.px"
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *Perl*
  - [Exec plugin](Plugin-Exec "wikilink")

## See also

  - [Munin homepage](http://munin.projects.linpro.no/)
  - [contrib/exec-munin.conf](https://github.com/collectd/collectd/blob/main/contrib/exec-munin.conf)
