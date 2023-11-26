| **Name:**         | IPVS plugin                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                           |
| **Callbacks:**    | init, read, shutdown                                                                           |
| **Status:**       | supported                                                                                      |
| **FirstVersion:** | [4.2](Version-4.2 "wikilink")                                                                  |
| **Copyright:**    | *1997* Steven Clarke, *1998–2004* Wensong Zhang, *2003–2004* Peter Kese, *2007* Sebastian Harl |
| **License:**      | GPLv2                                                                                          |
| **Manpage:**      | *n/a*                                                                                          |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                 |

The **IPVS plugin** extracts statistics from [IP Virtual Server](http://www.linuxvirtualserver.org/software/ipvs.html) (IPVS), the transport-layer load-balancer of the [Linux Virtual Server](http://www.linuxvirtualserver.org/) (LVS) project. It stores traffic and connections history for each of the *Real Servers* (RS) behind a local *Virtual Server* (VS). collectd must be run on *Directors* (in LVS jargon).

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - `<net/ip_vs.h>` or `<ip_vs.h>`
    These header files are part of the Linux kernel. To build this plugin, you need to install the kernel headers or the kernel sources and make sure the *configure* script looks in the right place. By default the configure script looks in ``"/lib/modules/`uname -r`/source"``. You can use the `KERNEL_DIR` environment variable to customize this behavior.
