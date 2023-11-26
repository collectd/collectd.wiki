<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>memcached plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>config, read</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-4.2" title="wikilink">4.2</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2007</em> Antony Dovgal, <em>2007–2009</em> Florian octo Forster, <em>2009</em> Doug MacEachern</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_memcached">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The memcached plugin connects to a [memcached daemon](http://www.danga.com/memcached/) and collects the number of connections and requests handled by the daemon, the CPU resources consumed, number of items cached, number of threads, and bytes sent and received.

## Synopsis

```
 <Plugin "memcached">
   Host "127.0.0.1"
   Port "11211"
 </Plugin>
```

## Example graph

The following example graph shows the number of requests to a memcached daemon. You can see the *set* requests and the *get* requests, split up into cache hits and misses, too.

![Plugin-memcached-requests.png](Plugin-memcached-requests.png "Plugin-memcached-requests.png")

## Dependencies

  - *none*

## See also

  - [memcachec plugin](Plugin-memcachec "wikilink")
