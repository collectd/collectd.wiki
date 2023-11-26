<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>TED plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>config, read, shutdown</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-4.7" title="wikilink">4.7</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2009</em> Eric Reed</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_ted">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **TED plugin** connects to a device named *“The Energy Detective”* (TED) and reads the current power going over connected power lines.

## Synopsis

```
 <Plugin "ted">
   Device "/dev/ttyUSB0"
   Retries 3
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *none*

## See also

  - <http://www.theenergydetective.com/>
