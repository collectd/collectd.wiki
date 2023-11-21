<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Processes plugin</p></th>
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
<td><p><a href="Version-3.2" title="wikilink">3.2</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2005</em> Lyonel Vincent, <em>2006–2008</em> Florian octo Forster, <em>2008</em> Oleg King, <em>2009</em> Sebastian Harl, <em>2009</em> Andrés J. Díaz, <em>2009</em> Manuel Sanmartin, <em>2010</em> Clément Stenac</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_processes">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **Processes plugin** collects the number of processes, grouped by their state (e. g. running, sleeping, zombies, etc.). In addition to that, it can select detailed statistics about selected processes, grouped by name.

If processes are selected (the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_processes) manpage can tell you how) the following information is gathered. All this information is aggregated by the process name.

  - Its *Resident Segment Size* (RSS; basically the amount of physical memory currently used by these processes)
  - Used user- and system-time (the "CPU usage")
  - The number of processes by that name
  - The number of threads (summed up over all the processes)
  - The number of open files (Linux only)
    <small>(Since [version-5.8](version-5.8 "wikilink"))</small>
  - The number of memory mapped files (Linux only)
    <small>(Since [version-5.8](version-5.8 "wikilink"))</small>
  - The rate of context switches (Linux only)
  - The rate of major and minor page faults.
  - Rough I/O-numbers (bytes written and read due to syscalls by the process).
    <small>(Since [version-4.9](version-4.9 "wikilink"))</small>

## Example Graphs

![Plugin-processes.png](Plugin-processes.png "Plugin-processes.png") ![Plugin-processes-rss.png](Plugin-processes-rss.png "Plugin-processes-rss.png")

## Dependencies

  - Linux, Solaris
      - `/proc`-file system
  - FreeBSD, Mac OS X
      - *libkvm*
  - AIX
      - `<procinfo.h>`
