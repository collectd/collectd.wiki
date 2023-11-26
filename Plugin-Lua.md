<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Lua plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>binding</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>config, read, write, shutdown</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-5.6" title="wikilink">5.6</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2010</em> Julien Ammous, <em>2010</em> Florian Forster<br />
<em>2016</em> Ruben Kerkhof</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td><p>MIT License</p></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd-lua.5.shtml">collectd-lua(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The Lua plugin implements a Lua interpreter into collectd. This makes it possible to write plugins in Lua which are executed by collectd without the need to start a heavy interpreter every interval. See [collectd-lua(5)](http://collectd.org/documentation/manpages/collectd-lua.5.shtml) for details.

This plugin is a *generic plugin*, i.e. it cannot work without configuration, because there is no reasonable default behavior. Please read [the *Plugin lua* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_lua) of the *collectd.conf(5)* manual page for an in-depth description of the plugin's configuration.

## Synopsis

```
 LoadPlugin lua
 # ...
 <Plugin lua>
   BasePath "/path/to/your/lua/scripts"
   Script "script1.lua"
   Script "script2.lua"
 </Plugin>
```

## Dependencies

## Caveats

## History

  - [5.6](Version-5.6 "wikilink"): The plugin was added to allow writing plugins using the Lua programming language.
  - [5.9](Version-5.9 "wikilink"): A memory leak was fixed.

## See also

  - [Python plugin](Plugin-Python "wikilink")
  - [Perl plugin](Plugin-Perl "wikilink")
  - [Java plugin](Plugin-Java "wikilink")
  - [Exec plugin](Plugin-Exec "wikilink")
