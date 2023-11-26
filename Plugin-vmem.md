| **Name:**         | vmem plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| **Type:**         | read                                                                                             |
| **Callbacks:**    | config, read                                                                                     |
| **Status:**       | supported                                                                                        |
| **FirstVersion:** | [4.4](Version-4.4 "wikilink")                                                                    |
| **Copyright:**    | *2008–2010* [Florian Forster](https://github.com/octo/)                                          |
| **License:**      | MIT License                                                                                      |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_vmem) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                   |

The **vmem plugin** collects information about the *virtual memory* subsystem of the kernel. Per default, information such as page-faults, page-in and page-out to and from memory and swap, and the total number of pages are collected. When *verbose* statistics are enabled, all page actions (allocations, refills, steals, …) are collected per zone (DMA, DMA32, …).

## Synopsis

```
 <Plugin vmem>
   Verbose false
 </Plugin>
```

## Example graphs

![vmem.png](vmem.png "vmem.png")

## Dependencies

  - Linux with `/proc` file system
