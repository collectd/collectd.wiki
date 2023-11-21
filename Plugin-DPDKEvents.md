<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>DPDK Events plugin</p></th>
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
<td><p><em>2017</em> Intel Corporation</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_dpdkevents">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The *dpdkevents* plugin collects events from DPDK such as link status of network ports and Keep Alive status of DPDK logical cores. In order to get Keep Alive events following requirements must be met:

  - DPDK \>= 16.07
  - support for Keep Alive implemented in DPDK application. More details can be found here: [dpdk keep alive](http://dpdk.org/doc/guides/sample_app_ug/keep_alive.html).

For a full description of available options please refer to the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_dpdkevents) manual page.

## Synopsis

```
 <Plugin "dpdkevents">
   <EAL>
     Coremask "0x1"
     MemoryChannels "4"
     FilePrefix "rte"
   </EAL>
   <Event "link_status">
     SendEventsOnUpdate true
     EnabledPortMask 0xffff
     PortName "interface1"
     PortName "interface2"
     SendNotification false
   </Event>
   <Event "keep_alive">
     SendEventsOnUpdate true
     LCoreMask "0xf"
     KeepAliveShmName "/dpdk_keepalive_shm_name"
     SendNotification false
   </Event>
 </Plugin>
```

## Example Graph

*None yet. Add one now\!*

## Dependencies

  - [dpdk](https://www.dpdk.org/)

<!-- end list -->

  - [dpdk source](https://git.dpdk.org/dpdk/)
