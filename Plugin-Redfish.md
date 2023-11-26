<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Redfish plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>init, config, read, shutdown</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-5.11" title="wikilink">5.11</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p>2018 Intel Corporation, Marcin Mozejko , Martin Kennelly , Adrian Boczkowski<br />
</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td><p>MIT License</p></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_redfish">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The **Redfish plugin** collects out-of-band sensor data from Redfish endpoints. It can get multiple resources from different hardware that supports the Redfish protocol.

The sensor types and sensor names are defined via configuration. The following types of Redfish sensors are supported:

| Redfish sensor type | Collectd sensor value type | collectd sensor units |
| ------------------- | -------------------------- | --------------------- |
| Power               | voltage                    | volts                 |
| Temperature         | temperature                | Celsius               |
| Fan                 | fanspeed                   | rpm                   |

## Synopsis

```
  <Plugin redfish>
    <Query "fans">
      Endpoint "/Chassis[0]/Thermal"
      <Resource "Fans">
        <Property "ReadingRPM">
          PluginInstance "chassis-1"
          Type "rpm"
        </Property>
      </Resource>
    </Query>
    <Query "temperatures">
      Endpoint "/Chassis[0]/Thermal"
      <Resource "Temperatures">
        <Property "ReadingCelsius">
          PluginInstance "chassis-1"
          Type "degrees"
        </Property>
      </Resource>
    </Query>
    <Query "voltages">
      Endpoint "/Chassis[0]/Power"
      <Resource "Voltages">
        <Property "ReadingVolts">
          PluginInstance "chassis-1"
          Type "volts"
        </Property>
      </Resource>
    </Query>
    <Service "local">
      Host "127.0.0.1:5000"
      User "user"
      Passwd "passwd"
      Queries "fans" "voltages" "temperatures"
    </Service>
  </Plugin>
```

### Parameters

The following configuration options are supported by Redfish collectd plugin:

| Name           | Description                                             |
| -------------- | ------------------------------------------------------- |
| Query          | Section defining a query performed on Redfish interface |
| Endpoint       | URI of the REST API Endpoint for accessing the BMC      |
| Resource       | Selects single resource or array to collect information |
| Property       | Selects property from which data is gathered            |
| PluginInstance | Plugin instance of collectd metric                      |
| Type           | Type of collectd metric                                 |
| TypeInstance   | Type instance of collectd metric                        |
| Service        | Section defining service to be sent requests            |
| Username       | BMC username                                            |
| Password       | BMC password                                            |
| Queries        | Queries to run                                          |

## Example graphs

*None yet. Add one now\!*

## Metrics

<table>
<thead>
<tr class="header">
<th><p><br />
Technology/<br />
<br />
Category</p></th>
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
Collectd</p></td>
<td><p><br />
Collectd daemon</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
None</p></td>
<td><p><br />
The userspace daemon that runs on individual hosts that collects platform metrics and relay them via plugin subscribers</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
<br />
<br />
<br />
<br />
Redfish</p></td>
<td><p><br />
Collectd plugin</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
None</p></td>
<td><p><br />
The redfish plugin collects information about sensors provided by BMC. Sensor types and sensor names are defined via configuration file.</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
<br />
<br />
<br />
<br />
Redfish</p></td>
<td><p><br />
Fan speed</p></td>
<td><p><br />
Double</p></td>
<td><p><br />
12600.00</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Redfish</p></td>
<td><p><br />
The current sensor status of Fan (fan speed).</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Colected Sensor Unit - RPM</p></td>
</tr>
<tr class="even">
<td><p><br />
Redfish</p></td>
<td><p><br />
Temperature</p></td>
<td><p><br />
Double</p></td>
<td><p><br />
39.00</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Redfish</p></td>
<td><p><br />
The current sensor status of temperature.</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Colected Sensor Unit - Celsius</p></td>
</tr>
<tr class="odd">
<td><p><br />
Redfish</p></td>
<td><p><br />
Power consumption</p></td>
<td><p><br />
Double</p></td>
<td><p><br />
1.22</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Redfish</p></td>
<td><p><br />
The current sensor status of power consumption.</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Colected Sensor Unit - Volts</p></td>
</tr>
</tbody>
</table>

## Implementation Details

To support the Redfish based sensor monitoring, the standard Redfish interfaces are used as mentioned in the [DMTF Redfish standard](https://www.dmtf.org/standards/redfish). The goal of the plugin is to utilise the standard REST API URLs to reach the sensor resources. In order to implement and utilize the Redfish interfaces one must understand the concept of resource maps in DMTF Redfish architecture.

![Collectd Redfish plugin architecture](redfish-plugin-dataflow.png "Collectd Redfish plugin architecture")

## Dependencies

  - [libredfish](https://github.com/DMTF/libredfish)
  - [libjansson](http://www.digip.org/jansson/)

## History

  - [5.11](Version-5.11 "wikilink") The Redfish plugin was added to collect out-of-band sensor data from Redfish endpoints.

## See also

  - [Plugin-Redfish/tests](Plugin-Redfish/tests "wikilink")
  - [Redfish technical overview](https://www.dmtf.org/sites/default/files/2017_12_RedfishTechnicalOverview.pdf)
  - [Redfish intro and overview](https://www.dmtf.org/sites/default/files/2017_12_Redfish_Introduction_and_Overview.pdf)
  - [Redfish plugin high level design documents](https://wiki.opnfv.org/display/fastpath/Redfish)
