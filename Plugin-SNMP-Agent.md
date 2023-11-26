<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>SNMP Agent plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>write</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>init, config, write, missing, shutdown</p></td>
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
<td><p><em>2017</em> Intel Corporation, Roman Korynkevych<br />
Serhiy Pshyk<br />
</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td><p>MIT License</p></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_snmp_agent">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The *SNMP Agent plugin* is an [AgentX subagent](http://www.net-snmp.org/tutorial/tutorial-5/toolkit/demon/) that receives and handles queries from SNMP master agent and returns the data collected by read plugins. The SNMP Agent plugin handles requests only for OIDs specified in configuration file. To handle SNMP queries the plugin gets data from collectd and translates requested values from collectd's internal format to SNMP format.

This plugin is a *generic plugin*, i.e. it cannot work without configuration, because there is no reasonable default behavior. Please read [the *Plugin snmp\_agent* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_snmp_agent) of the *collectd.conf(5)* manual page for an in-depth description of the plugin's configuration.

## Synopsis

```
 <nowiki><Plugin snmp_agent>
   <Data "memAvailReal">
     Plugin "memory"
     Type "memory"
     TypeInstance "free"
     OIDs "1.3.6.1.4.1.2021.4.6.0"
   </Data>
   <Table "ifTable">
     IndexOID "IF-MIB::ifIndex"
     SizeOID "IF-MIB::ifNumber"
     <Data "ifDescr">
       Instance true
       Plugin "interface"
       OIDs "IF-MIB::ifDescr"
     </Data>
     <Data "ifOctets">
       Plugin "interface"
       Type "if_octets"
       TypeInstance ""
       OIDs "IF-MIB::ifInOctets" "IF-MIB::ifOutOctets"
     </Data>
   </Table>
 </Plugin></nowiki>
```

### Parameters

For more information on the configuration parameters, see [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_snmp_agent).

## Example graph

*None yet. Add one now\!*

## Dependencies

  - [libnetsnmp](http://www.net-snmp.org/)
  - [libnetsnmpagent](http://www.net-snmp.org/)

## Caveats

## History

  - [5.8](Version-5.8 "wikilink"): This new plugin implements an SNMP AgentX subagent that receives and handles queries from SNMP master agent and returns configured metrics.
  - [5.9](Version-5.9 "wikilink"): Multiple key indexes to snmp table and other new features have been added, refactoring, coverity scan issues have been fixed.

## See also

  - [SNMP Agent plugin high level description document](https://wiki.opnfv.org/display/fastpath/SNMP+Agent+HLD)
