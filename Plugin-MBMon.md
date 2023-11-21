<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>MBMon plugin</p></th>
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
<td><p><a href="Version-3.11" title="wikilink">3.11</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2006</em> Flavio Stanchina, <em>2006–2007</em> Florian octo Forster</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_mbmon">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **MBMon plugin** uses [mbmon](http://www.nt.phys.kyushu-u.ac.jp/shimizu/download/download.html) to collect information from mainboard sensors, such as temperatures, fan rotation speeds and voltages. It is similar in nature to the [Sensors](Plugin-Sensors "wikilink") plugin.

## Synopsis

```
 <Plugin "mbmon">
   Host "127.0.0.1"
   Port "411"
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *none*
