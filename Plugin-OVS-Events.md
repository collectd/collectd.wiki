<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>OVS Events plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>config, init, read, shutdown</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-5.8" title="wikilink">5.8</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2017–2018</em> Intel Corporation</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_ovs_events">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

Open vSwitch, sometimes abbreviated as OvS, is a production-quality open-source implementation of a distributed virtual multi-layer switch. The main purpose of Open vSwitch is to provide a switching stack for hardware virtualisation environments, while supporting multiple protocols and standards used in computer networks.

## Synopsis

```
 LoadPlugin ovs_events    
 <Plugin "ovs_events">
     <Instance default>
         Port 6640
         Address "127.0.0.1"
         Socket "/var/run/openvswitch/db.sock"
         Interfaces "br0" "veth0
         DispatchValues false
     </Instance>
     SendNotification true
 </Plugin>
```

### Parameters

The following configuration options should be supported by ovs\_events collectd plugin:

<table>
<thead>
<tr class="header">
<th><p><br />
Name</p></th>
<th><p><br />
Description</p></th>
<th><p><br />
Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><br />
Interval</p></td>
<td><p><br />
The interval within which to retrieve statistics on monitored interfaces in seconds.</p></td>
<td><p><br />
Interval option is supported by collectd and is defined in <LoadPlugin> block. No additional functionality should be developed in ovs_events plugin to support this option.</p></td>
</tr>
<tr class="even">
<td><p><br />
SendNotification</p></td>
<td><p><br />
If set to true, OVS link notifications (interface status and OVS DB connection terminate) are sent to collectd. Default value is true.</p></td>
<td><p><br />
true/false</p></td>
</tr>
<tr class="odd">
<td><p><br />
Instance</p></td>
<td><p><br />
This block describes the OVS DB server configuration. The name of the instance must be provided by the user. If no instance is configured, the default instance with default configuration is used.</p></td>
<td><p><br />
Block.<br />
<br />
E.g.:<br />
<br />
<Instance name> … </Instance></p></td>
</tr>
</tbody>
</table>

Instance block configuration options:

<table>
<thead>
<tr class="header">
<th><p><br />
Name</p></th>
<th><p><br />
Description</p></th>
<th><p><br />
Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><br />
Address</p></td>
<td><p><br />
The address of the OVS DB server JSON-RPC interface used by the plugin. To enable the interface, OVS DB daemon should be running with &quot;--remote=ptcp:&quot; option. See ovsdb-server(1) for more details. The option may be either network hostname, IPv4 numbers-and-dots notation or IPv6 hexadecimal string format. Defaults to 'localhost'.</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Port</p></td>
<td><p><br />
TCP-port to connect to. Either a service name or a port number may be given. Defaults to 6640.</p></td>
<td><p><br />
true/false</p></td>
</tr>
<tr class="odd">
<td><p><br />
Socket</p></td>
<td><p><br />
The UNIX domain socket path of OVS DB server JSON-RPC interface used by the plugin. To enable the interface, the OVS DB daemon should be running with &quot;--remote=punix:&quot; option. See ovsdb-server(1) for more details. If this option is set, Address and Port options are ignored.</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Interfaces</p></td>
<td><p><br />
List of interface names to be monitored by this plugin. If this option is not specified or is empty then all OVS connected interfaces on all bridges are monitored. Default: empty (all interfaces on all bridges are monitored)</p></td>
<td><p><br />
e.g: “br0”, “et0”</p></td>
</tr>
<tr class="odd">
<td><p><br />
DispatchValues</p></td>
<td><p><br />
Dispatch the OVS DB interface link status value with configured plugin interval. Defaults to false. Please note, if SendNotification and DispatchValues options are false, no OVS information will be provided by the plugin.</p></td>
<td><p><br />
true/false</p></td>
</tr>
<tr class="even">
<td><p><br />
NotifyInterfaceAdd</p></td>
<td><p><br />
Currently when a new interface is added a notification will show that the link status has change to down. This option allows the user to suppress this notification by setting NotifyInterfaceAdd to false.</p></td>
<td><p><br />
true/false</p></td>
</tr>
</tbody>
</table>

## Metrics

## See also

  - [Plugin-Intel-PMU-Tests](Plugin-Intel-PMU-Tests "wikilink")
  - [Openvswitch plugin high level design document](https://wiki.opnfv.org/display/fastpath/Openvswitch)
