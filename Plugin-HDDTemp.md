<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>HDDTemp plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>config, init, read</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-3.1" title="wikilink">3.1</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2005–2006</em> Vincent Stehlé, <em>2006–2007</em> Florian octo Forster, <em>2008</em> Sebastian Harl</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_hddtemp">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **HDDTemp plugin** collects the temperature of hard disks. The temperatures are provided via SMART and queried by the external [hddtemp](http://www.guzu.net/linux/hddtemp.php) daemon.

## Synopsis

```
 <Plugin "hddtemp">
   Host "127.0.0.1"
   Port "7634"
   TranslateDevicename true
 </Plugin>
```

## Example graph

![Plugin-hddtemp.png](Plugin-hddtemp.png "Plugin-hddtemp.png")

## Dependencies

  - [hddtemp](https://savannah.nongnu.org/projects/hddtemp/)
