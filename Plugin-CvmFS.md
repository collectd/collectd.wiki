<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>CvmFS plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p><em>n/a</em></p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>external</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-5.8" title="wikilink">5.8</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2018</em> CERN</p></td>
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

## Homepage

<http://github.com/cvmfs/collectd-cvmfs>

The **CvmFS plugin** monitors CvmFS clients.

It can report the time to mount CvmFS, the memory consumption of the cvmfs2 process. In addition the extended attribute values that CvmFS reports can be reported.

## Synopsis

```
 <Plugin "python">
  Import "collectd_cvmfs"
  <Module "collectd_cvmfs">
   Repo "alice.example.org" "atlas.example.org"
   Repo "ams.example.org"
   MountTime True
   Memory True
   Attribute ndownload nioerr
   Attribute usedfd
   Interval "300"
  </Module>
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - CvmFS - <https://cernvm.cern.ch/portal/filesystem>
  - *python*
  - [Python plugin](Plugin-Python "wikilink")
