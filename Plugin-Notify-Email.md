<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Notify Email plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>notification</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>config, init, notification, shutdown</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-4.5" title="wikilink">4.5</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2008</em> Oleg King, <em>2008</em> Florian octo Forster</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_notify_email">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **Notify Email plugin** uses [libESMTP](http://www.stafford.uklinux.net/libesmtp/) to send notifications to a configured email address(es).

This plugin is a *generic plugin*, i.e. it cannot work without configuration, because there is no reasonable default behavior. Please read [the *Plugin notify\_email* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_notify_email) of the *collectd.conf(5)* manual page for an in-depth description of the plugin's configuration.

## Synopsis

```
 <Plugin "notify_email">
   From "collectd@somewhere"
   Recipient "admin0@somewhere"
   Recipient "admin1@somewhere"
 </Plugin>
```

## Dependencies

  - [libESMTP](http://www.stafford.uklinux.net/libesmtp/)
