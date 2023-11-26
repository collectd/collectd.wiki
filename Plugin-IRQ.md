<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>IRQ plugin</p></th>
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
<td><p><a href="Version-4.0" title="wikilink">4.0</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2007</em> Peter Holik, <em>2007</em> Florian octo Forster</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_irq">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **IRQ plugin** collects the number of times each interrupt has been handled by the operating system.

## Synopsis

```
 <Plugin "irq">
   IRQ "23"
   IgnoreSelected true
 </Plugin>
```

## Example graphs

![IRQ.png](IRQ.png "IRQ.png")

## Dependencies

  - Linux
      - `/proc`-file system
