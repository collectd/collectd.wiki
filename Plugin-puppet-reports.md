| **Name:**         | puppet\_reports plugin                         |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | *n/a*                                          |
| **Status:**       | external                                       |
| **FirstVersion:** | *n/a*                                          |
| **Copyright:**    | *2012* Exoscale                                |
| **License:**      | MIT License                                    |
| **Manpage:**      | *n/a*                                          |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The **puppet\_reports plugin** parses puppet catalogs and produces metrics for the last run. The plugin is written by *Pierre-Yves Ritschard* in *Python* and is used via the [Python plugin](Plugin-Python "wikilink").

## Synopsis

```
 LoadPlugin python
 <Plugin python>
   ModulePath "/usr/lib/collectd"

   Import puppet_reports

   <Module puppet_reports>
     ReportsDir /var/lib/puppet/reports
     Verbose false
   </Module>
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *python*
  - *pyyaml*
  - [Python plugin](Plugin-Python "wikilink")

## External links

  - <http://github.com/exoscale/collectd-puppet-reports>
    Official Git repository at GitHub
