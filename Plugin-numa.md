| **Name:**         | numa plugin                                    |
| ----------------- | ---------------------------------------------- |
| **Type:**         | read                                           |
| **Callbacks:**    | config, init, read                             |
| **Status:**       | supported                                      |
| **FirstVersion:** | [5.1](Version-5.1 "wikilink")                  |
| **Copyright:**    | *2012* Florian octo Forster                    |
| **License:**      | MIT License                                    |
| **Manpage:**      |                                                |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink") |

The "numa" plugin reports statistics of the Non-Uniform Memory Access (NUMA) subsystem of Linux. It uses the information reported in `/sys/devices/system/node/nodeXY/numastat`:

  - numa\_hit
  - numa\_miss
  - numa\_foreign
  - interleave\_hit
  - local\_node
  - other\_node

See the kernel documentation [1](https://www.kernel.org/doc/Documentation/numastat.txt) or the numastat manpage [2](http://man7.org/linux/man-pages/man8/numastat.8.html) for more info on these values.

## Example graphs

![ccosndli0110-numa.png](ccosndli0110-numa.png "ccosndli0110-numa.png")

## Dependencies

  - *Linux*
