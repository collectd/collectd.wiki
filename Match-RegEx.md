<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>RegEx match</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>match</p></td>
</tr>
<tr class="even">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="odd">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-4.6" title="wikilink">4.6</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2008</em> Sebastian Harl<br />
<em>2008</em> Florian octo Forster</p></td>
</tr>
<tr class="odd">
<td><p><strong>License:</strong></p></td>
<td><p>GPLv2</p></td>
</tr>
<tr class="even">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#available_matches">collectd.conf(5)</a></p></td>
</tr>
<tr class="odd">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Matches" title="wikilink">List of Matches</a></p></td>
</tr>
</tbody>
</table>

## Description

The **RegEx match** uses *regular expressions* to match values using their [identifier](identifier "wikilink"). The *identifier* consists of the five parts that are used to identify each [value-list](value-list "wikilink"): Host, plugin, plugin instance, type, and type instance. You can configure one *regular expression* for each part – the *RegEx* match matches if all *regular expressions* match.

## Synopsis

```
 LoadPlugin "match_regex"
 <Chain "PreCache">
   <Rule "ignore_non_fqdn">
     <Match "regex">
       Host "^[^\\.]*$"
       Invert false
     </Match>
     Target "stop"
   </Rule>
 </Chain>
```

The above example matches all values, where the *host* field does not contain at least one dot, and ignore them. This can be useful on server instances to filter out values from hosts that do not report their name as *fully qualified domain name* (FQDN).

## Dependencies

  - *none*

## History

The *RegEx* match has been available since [Version-4.6](Version-4.6 "wikilink").
