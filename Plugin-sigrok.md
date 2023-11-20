The **sigrok plugin** …

<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>sigrok plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>config, init,shutdown</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-5.4" title="wikilink">5.4</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2013</em> Bert Vermeulen</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_sigrok">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

## Description

The *sigrok* project aims at creating a portable, cross-platform, Free/Libre/Open-Source signal analysis software suite that supports various device types, such as logic analyzers, MSOs, oscilloscopes, multimeters, LCR meters, sound level meters, thermometers, hygrometers, anemometers, light meters, DAQs, dataloggers, function generators, spectrum analyzers, power supplies, GPIB interfaces, and more.

The **sigrok plugin** is a fully fledged *libsigrok* client, and can use any supported hardware to feed measurements to collectd. Only analog sources are supported.

Hardware supported by *libsigrok* generally provides samples at much higher than 1Hz. The default output plugin in *collectd*, [RRDtool](Plugin-RRDtool "wikilink"), cannot deal with updates more than once per second, so the `MinimumInterval` keyword is recommended in this case.

## Synopsis

collectd configuration:

```
 <Plugin "sigrok">
    LogLevel 3
    <Device "Sound level">
        Driver "cem-dt-885x"
        Conn "/dev/ttyUSB3"
        MinimumInterval 1
    </Device>
    <Device "Temperature">
        Driver "uni-t-ut32x"
        conn "1a86.e008"
        MinimumInterval 1
    </Device>
 </Plugin>
```

## Example graphs

![sigrok-spl.png](sigrok-spl.png "sigrok-spl.png") ![sigrok-temp.png](sigrok-temp.png "sigrok-temp.png")

## Dependencies

  - [libsigrok](http://sigrok.org/wiki/Libsigrok)
