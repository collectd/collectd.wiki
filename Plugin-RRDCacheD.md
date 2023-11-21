| **Name:**         | RRDCacheD plugin                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------------- |
| **Type:**         | write                                                                                                 |
| **Callbacks:**    | config, init, read, shutdown, write                                                                   |
| **Status:**       | supported                                                                                             |
| **FirstVersion:** | [4.6](Version-4.6 "wikilink")                                                                         |
| **Copyright:**    | *2008–2013* [Florian Forster](https://github.com/octo/)                                               |
| **License:**      | MIT License                                                                                           |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_rrdcached) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                        |

The **RRDCacheD plugin** connects to the “RRD caching daemon”, *rrdcached* and submits updates for *RRD* files to that daemon. *rrdcached* is based on the [RRDtool plugin](Plugin-RRDtool "wikilink") of *collectd* and basically uses the same principles that are described in “[Inside-the-RRDtool-plugin](Inside-the-RRDtool-plugin "wikilink")”.

Having the cache in a separate process is some more work to set up, but has nice benefits, especially for big setups: You can restart *collectd* without flushing the cache, have the cache on a remote server and, of course, applications other than *collectd* can make use of it.

*rrdcached* has been included in the *RRDtool* distribution since version 1.4.

## Synopsis

```
 <Plugin "rrdcached">
   DaemonAddress "unix:/var/run/rrdcached.sock"
   DataDir "/var/lib/collectd/rrd"
   CreateFiles true
 </Plugin>
```

## Example graphs

![Rrdcached-write-updates.png](Rrdcached-write-updates.png "Rrdcached-write-updates.png")
Number of write operations per second.

![RRDCacheD-operations-write-data-sets.png](RRDCacheD-operations-write-data-sets.png "RRDCacheD-operations-write-data-sets.png")
Values written to disk per second. Since many values are written in one write operation, the number of write operations per second is *much* lower. As you can see if you compare this graph with the one above, there are in average 490 data sets in one write operation.

![Rrdcached-receive-update.png](Rrdcached-receive-update.png "Rrdcached-receive-update.png")
Number of update commands received per second.

![Rrdcached-journal-bytes.png](Rrdcached-journal-bytes.png "Rrdcached-journal-bytes.png")
Bytes per second written to the journal.

![Rrdcached-queue-length.png](Rrdcached-queue-length.png "Rrdcached-queue-length.png")
Length of the update queue.

![Rrdcached-tree-nodes.png](Rrdcached-tree-nodes.png "Rrdcached-tree-nodes.png")
Number of nodes (RRD files) in the binary search tree of the caching daemon.

![Rrdcached-tree-depth.png](Rrdcached-tree-depth.png "Rrdcached-tree-depth.png")
Depth of the binary search tree used by the daemon. This is basically the number of comparisons needed to find any file in the tree.

## See also

  - [Inside-the-RRDtool-plugin](Inside-the-RRDtool-plugin "wikilink")
  - [RRDtool plugin](Plugin-RRDtool "wikilink")

## Dependencies

  - [librrd](http://oss.oetiker.ch/rrdtool/) (≧ 1.4. Version 1.3 is *not* recent enough\!)
