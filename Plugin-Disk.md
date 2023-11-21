| **Name:**         | Disk plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| **Type:**         | read                                                                                             |
| **Callbacks:**    | config, init, read                                                                               |
| **Status:**       | supported                                                                                        |
| **FirstVersion:** | [1.5](Version-1.5 "wikilink")                                                                    |
| **Copyright:**    | *2005–2008* Florian octo Forster, *2009* Manuel Sanmartin                                        |
| **License:**      | GPLv2                                                                                            |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_disk) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                   |

The **Disk plugin** collects performance statistics of hard-disks and, where supported, partitions. While the “octets” and “operations” are quite straight forward, the other two datasets need a little explanation:

  - *“merged”* are the number of operations, that could be merged into other, already queued operations, i. e. one physical disk access served two or more logical operations. Of course, the higher that number, the better.
  - *“time”* is the average time an I/O-operation took to complete. Since this is a little messy to calculate take the actual values with a grain of salt.

Since [5.5](Version-5.5 "wikilink") there are also additional metrics on the Linux platform:

  - *“io\_time”* - time spent doing I/Os (ms). You can treat this metric as a device load percentage (Value of 1 sec time spent matches 100% of load).
  - *“weighted\_io\_time”* - measure of both I/O completion time and the backlog that may be accumulating.
  - *“pending\_operations”* - shows queue size of pending I/O operations.

For details about these metrics you can also read [kernel documentation](https://www.kernel.org/doc/Documentation/iostats.txt) (Explanations of fields "Field 9", "Field 10" and "Field 11").

## Synopsis

```
 <Plugin "disk">
   Disk "sda"
   Disk "/^hd/"
   IgnoreSelected false
 </Plugin>
```

## Example graphs

![Plugin-disk-merged.png](Plugin-disk-merged.png "Plugin-disk-merged.png")

![Plugin-disk-octets.png](Plugin-disk-octets.png "Plugin-disk-octets.png")

![Plugin-disk-ops.png](Plugin-disk-ops.png "Plugin-disk-ops.png")

![Plugin-disk-time.png](Plugin-disk-time.png "Plugin-disk-time.png")

![Plugin-disk-io-time.png](Plugin-disk-io-time.png "Plugin-disk-io-time.png")

![Plugin-disk-pending-operations.png](Plugin-disk-pending-operations.png "Plugin-disk-pending-operations.png")

## Dependencies

  - Linux
      - Either `/proc/diskstats` (Linux 2.6) or `/proc/partitions` (Linux 2.4)
  - Darwin / Mac OS X
      - [I/O Kit framework](http://developer.apple.com/documentation/DeviceDrivers/Conceptual/IOKitFundamentals/index.html)
  - Solaris
      - `libkstat(3KSTAT)`
  - AIX
      - *libperfstat(3)*
  - FreeBSD
      - [libgeom(3)](https://www.freebsd.org/cgi/man.cgi?query=libgeom)
