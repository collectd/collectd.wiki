<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>haproxy.rb plugin</p></th>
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
<td><p><em>n/a</em></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2009</em> Clinicsoft. LLC</p></td>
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

The **haproxy.rb plugin** connects to the load balancing software *HAproxy* and requests status output. It parses the output and dispatches statistics (traffic, sessions) to *collectd*. The plugin is written by *Ryan Schlesinger* in *Ruby* and is used via the [Exec plugin](Plugin-Exec "wikilink").

## Synopsis

```
 LoadPlugin exec
 <Plugin exec>
   # userid plugin-executable plugin-args
   Exec "haproxy" "/usr/lib/collectd/plugins/haproxy" \
     "-s" "/home/haproxy/haproxy-stat" \
     "-i" "i-cfeba9a6" \
     "-e" "bck_lb" \
     "-n" "www" \
     "-w" "10"
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - *Ruby*
  - [Exec plugin](Plugin-Exec "wikilink")

## External links

  - <git://github.com/ryansch/haproxy-collectd-plugin.git>
    git clone URL
  - <http://github.com/ryansch/haproxy-collectd-plugin>
    Official Git repository at GitHub
