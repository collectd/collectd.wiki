<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>CPUFreq plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>init, read</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-3.4" title="wikilink">3.4</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2005–2007</em> Peter Holik</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><em>n/a</em></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

## Description

The *CPUFreq* plugin collects the current CPU's frequency, mostly for mobile computers.

## Example graph

![Plugin-cpufreq.png](Plugin-cpufreq.png "Plugin-cpufreq.png")

## Dependencies

  - Linux
      - `/sys/devices/system/cpu/cpu`*`0`*`/cpufreq/scaling_cur_freq`
