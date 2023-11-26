<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Hugepages plugin</p></th>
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
<td><p><a href="Version-5.7" title="wikilink">5.7</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2016</em> Intel Corporation</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_hugepages">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The purpose of *hugepages* plugin is to report the number of free and used huge pages on a system for intelligent workload placement. Huge pages can be used by applications to improve performance such as the memory backing for virtual machines. They are allocated per socket across a platform through configuration files or systemctl. Huge pages help improve the performance of applications by reducing the TLB lookups as the page size is increased from 4KB to 2MB or 1GB. Please note, 1GB huge pages must be configured through grub so they are allocated at boot up time. To collect *hugepages* information, the following directories are read:

  - */sys/devices/system/node/\*/hugepages*
  - */sys/kernel/mm/hugepages*

The plugin reads the *free\_hugepages*, *surplus* and *nr\_hugepages* files under the directories listed above, determines the used pages (*nr\_hugepages + surplus pages - free\_hugepages*) and reports the free and used huge pages on a per node level or what’s available across the system (per hugepage size), results are available in terms of:

  - The number
  - The size in bytes
  - The percentage

For a full description of available options please refer to the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_hugepages) manual page.

## Synopsis

```
  <Plugin hugepages>
    ReportPerNodeHP  true
    ReportRootHP     true
    ValuesPages      true
    ValuesBytes      false
    ValuesPercentage false
  </Plugin>
```

## Example Graph

*None yet. Add one now\!*

## Dependencies

  -
## See also

  - [Plugin-Hugepages/tests](Plugin-Hugepages/tests "wikilink")
  - [Hugepages plugin high level design document](https://wiki.opnfv.org/display/fastpath/Hugepages)
