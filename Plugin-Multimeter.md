<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Multimeter plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>init, read, shutdown</p></td>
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
<td><p><em>2005–2006</em> Peter Holik</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_multimeter">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **Multimeter plugin** reads a value (usually a voltage or current) from a multimeter connected to a serial bus. The plugin tries `/dev/ttyS0` … `/dev/ttyS9` in order to find a multimeter – no configuration is possible.

The multimeter used for development was a *Metex M-4650CR*.

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *none*
