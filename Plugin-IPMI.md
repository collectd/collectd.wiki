| **Name:**         | IPMI plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| **Type:**         | read                                                                                             |
| **Callbacks:**    | config, init, read, shutdown                                                                     |
| **Status:**       | supported                                                                                        |
| **FirstVersion:** | [4.4](Version-4.4 "wikilink")                                                                    |
| **Copyright:**    | *2008–2009* Florian octo Forster, *2008* Peter Holik, *2009* Bruno Prémont                       |
| **License:**      | GPLv2                                                                                            |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_ipmi) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                   |

The **IPMI plugin** uses the [OpenIPMI library](http://openipmi.sourceforge.net/) to read hardware sensors from servers using the *Intelligent Platform Management Interface* (IPMI). IPMI is very common with server hardware but usually not available in consumer hardware.

It might be reasonable to start with no specific configuration for sensors and look up the exact names after suitable sensor data has been logged since the strings needed aren't exactly *ipmitool sdr* names.

## Synopsis

```
 <Plugin "ipmi">
     Sensor "some_sensor"
     Sensor "another_one"
     IgnoreSelected false
     NotifySensorAdd false
     NotifySensorRemove true
     NotifySensorNotPresent false
     SELEnabled false
     SELClearEvent false
 </Plugin>
```

### Parameters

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
The interval within which to retrieve information about sensors in seconds</p></td>
<td><p><br />
Interval option is supported by collectd and is defined in <LoadPlugin> block. No additional functionality should be developed in ipmi plugin to support this option.</p></td>
</tr>
<tr class="even">
<td><p><br />
Sensor</p></td>
<td><p><br />
Selects sensors to collect information.</p></td>
<td><p><br />
Depends on ignoreSelected.</p></td>
</tr>
<tr class="odd">
<td><p><br />
IgnoreSelected</p></td>
<td><p><br />
If TRUE, selects all sensors except those defined in Sensor. Else all sensors from the list of Sensor will be selected.</p></td>
<td><p><br />
If no configuration if given, the ipmi plugin will collect data from all sensors found.</p></td>
</tr>
<tr class="even">
<td><p><br />
NotifySensorAdd</p></td>
<td><p><br />
Enables or disables notification to be send when sensor appears.</p></td>
<td><p><br />
If a sensor appears after initialization time of a minute a notification is sent.</p></td>
</tr>
<tr class="odd">
<td><p><br />
NotifySensorRemove</p></td>
<td><p><br />
Enables or disables notification to be send when sensor disappears.</p></td>
<td><p><br />
If a sensor disappears a notification is sent.</p></td>
</tr>
<tr class="even">
<td><p><br />
NotifySensorNotPresent</p></td>
<td><p><br />
Enables or disables notification to be send when sensor has been (un)plugged.</p></td>
<td><p><br />
If you have for example dual power supply and one of them is (un)plugged then a notification is sent.</p></td>
</tr>
<tr class="odd">
<td><p><br />
SELEnabled</p></td>
<td><p><br />
Enables or disables subscription for SEL events.</p></td>
<td><p><br />
If system event log (SEL) is enabled, plugin will listen for sensor threshold and discrete events. When event is received the notification is sent.</p></td>
</tr>
<tr class="even">
<td><p><br />
SELClearEvent</p></td>
<td><p><br />
Enables or Disables clearing the event after successful handling.</p></td>
<td><p><br />
If SEL clear event is enabled, plugin will delete event from SEL list after it is received and successfully handled. In this case other tools that are subscribed for SEL events will receive an empty event.</p></td>
</tr>
</tbody>
</table>

## Metrics

<table>
<thead>
<tr class="header">
<th><p><br />
Technology/Category</p></th>
<th><p><br />
Metric/Feature Name</p></th>
<th><p><br />
Date Type</p></th>
<th><p><br />
Format Example</p></th>
<th><p><br />
Collectd Release</p></th>
<th><p><br />
Collectd Plugin</p></th>
<th><p><br />
Description</p></th>
<th><p><br />
Dependencies</p></th>
<th><p><br />
Limitations</p></th>
<th><p><br />
Comments</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><br />
IPMI</p></td>
<td><p><br />
Fan Speed</p></td>
<td><p><br />
Char &amp; Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
ipmi</p></td>
<td><p><br />
Reads multiple fan speed</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets Metric from SDR.</p></td>
</tr>
<tr class="even">
<td><p><br />
IPMI</p></td>
<td><p><br />
Air Flow</p></td>
<td><p><br />
Char &amp; Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
ipmi</p></td>
<td><p><br />
Reads systemair flow data of system chassis</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets Metric from SDR.</p></td>
</tr>
<tr class="odd">
<td><p><br />
IPMI</p></td>
<td><p><br />
Power Supply</p></td>
<td><p><br />
Char &amp; Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
ipmi</p></td>
<td><p><br />
Read the power supply for the CPU</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets Metric from SDR.</p></td>
</tr>
<tr class="even">
<td><p><br />
IPMI</p></td>
<td><p><br />
Thermal Control</p></td>
<td><p><br />
Char &amp; Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
ipmi</p></td>
<td><p><br />
Reads the Thermal Control percentage for CPU</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets Metric from SDR.</p></td>
</tr>
<tr class="odd">
<td><p><br />
IPMI</p></td>
<td><p><br />
Temperature</p></td>
<td><p><br />
Char &amp; Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
ipmi</p></td>
<td><p><br />
Reads temperature of different compenents in the base board</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets Metric from SDR.</p></td>
</tr>
<tr class="even">
<td><p><br />
IPMI</p></td>
<td><p><br />
Voltage</p></td>
<td><p><br />
Char &amp; Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
ipmi</p></td>
<td><p><br />
Reads voltage on system board</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets Metric from SDR.</p></td>
</tr>
</tbody>
</table>

## Example graphs

![IPMI.png](IPMI.png "IPMI.png")

## Dependencies

  - [OpenIPMI library](http://openipmi.sourceforge.net/)

## See Also

  - [IPMI plugin high level design document](https://wiki.opnfv.org/display/fastpath/IPMI)
