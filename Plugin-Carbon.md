<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Carbon/Graphite plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>write</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>write</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>deprecated</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-4.9" title="wikilink">4.9</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2010</em> Gregory Szorc</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="https://github.com/indygreg/collectd-carbon/blob/master/README.md">README.md</a> (from project)</p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The *Carbon* plugin writes data collected by *collectd* to Carbon, [Graphite](http://graphite.wikidot.com/start)'s storage API. It can be found at [`indygreg/collectd-carbon`](http://github.com/indygreg/collectd-carbon)

In essence, this is an alternative writer to RRD. Graphite's web UI has very compelling features, such as interactive graphs and dynamic functions.

For [version-5.1](version-5.1 "wikilink") and later using the [Write Graphite plugin](Plugin-Write-Graphite "wikilink") is highly recommended.

## Synopsis

```

 <LoadPlugin "python">
   Globals true
 </LoadPlugin>

 Import "carbon_writer"
 <Module carbon_writer>
   LineReceiverHost "myhost.mydomain"
   LineReceiverPort 2003
   DeriveCounters true
   TypesDB "/usr/share/collectd/types.db"
 </Module>
```

## Example graphs

Uses Graphite for rendering. See <http://graphite.wikidot.com/screen-shots> for some examples.

## Caveats

### Globals

If using versions [4.9](Version-4.9 "wikilink") or [4.10](Version-4.10 "wikilink"), be sure to load the [Python plugin](Plugin-Python "wikilink") with the *Globals* option set to *true*. Otherwise the Carbon module will *not* work properly. The appropriate configuration for loading the *Python plugin* is:

```
 <LoadPlugin "python">
   Globals true
 </LoadPlugin>
```

Versions before 4.9 don't support this option; it's possible the *Carbon plugin* doesn't work with these versions of *collectd*. [Version-5.0](Version-5.0 "wikilink") and later will automatically set this flag for the *Python plugin*, so the above syntax isn't required but still legal.

## See also

  - [Write Graphite plugin](Plugin-Write-Graphite "wikilink")
    C-based plugin to send data to Graphite / Carbon efficiently. Included in *collectd* since [version-5.1](version-5.1 "wikilink").

## Dependencies

  - [Python plugin](Plugin-Python "wikilink")
