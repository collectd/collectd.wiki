<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>DCPMM plugin</p></th>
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
<td><p><em>2019</em> Intel Corporation, Hari TG</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_dcpmm">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The *dcpmm plugin* will collect Intel(R) Optane(TM) DC Persistent Memory (DCPMM) related performance and health statistics. The plugin requires root privileges to perform the statistics collection.

## Synopsis

  -
    *→ See: [Plugin-DCPMM/Config](Plugin-DCPMM/Config "wikilink")*

<!-- end list -->

```
 <Plugin "dcpmm">
   Interval 10.0
   CollectHealth false
   CollectPerfMetrics true
   EnableDispatchAll false
 </Plugin>
```

### Parameters

| Name                | Description                                                                                                        | Comment                                                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Interval            | The collection interval in seconds at which the metric counts are collected                                        | Defaults to global Interval value. This will override the global Interval value for dcpmm plugin. None of the other plugins will be affected. |
| CollectHealth       | Health information metrics will be collected if set to true                                                        | Default value is false.                                                                                                                       |
| CollectdPerfMetrics | Memory performance metrics will be collected if set to true                                                        | Default value is true.                                                                                                                        |
| EnableDispatchAll   | This parameter helps to seamlessly enable simultaneous health and memory performance metrics collection in future. | This is unused at the moment and must always be false.                                                                                        |

## Metrics

The DCPMM plugin collects health metrics or performance metrics (currently doesn't support collecting both sets of metrics simultaneously).

### Health Information Metrics

The health information metrics are the following:

| Metric                       | Description                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| health\_status               | Overall health summary (0: normal | 1: non-critical | 2: critical | 3: fatal).     |
| lifespan\_remaining          | The module’s remaining life as a percentage value of factory expected life span.   |
| lifespan\_used               | The module’s used life as a percentage value of factory expected life span.        |
| power\_on\_time              | The lifetime the DIMM has been powered on in seconds.                              |
| uptime                       | The current uptime of the DIMM for the current power cycle in seconds.             |
| last\_shutdown\_time         | The time the system was last shutdown. The time is represented in epoch (seconds). |
| media\_temperature           | The media’s current temperature in degree Celsius.                                 |
| controller\_temperature      | The controller’s current temperature in degree Celsius.                            |
| max\_media\_temperature      | The media’s the highest temperature reported in degree Celsius.                    |
| max\_controller\_temperature | The controller’s highest temperature reported in degree Celsius.                   |
| tsc\_cycles                  | The number of tsc cycles during each interval.                                     |
| epoch                        | The timestamp in seconds at which the metrics are collected from DCPMM DIMMs.      |

### Memory Performance Metrics

The Health information metrics are the following:

| Metric                | Description                                                                         |
| --------------------- | ----------------------------------------------------------------------------------- |
| total\_bytes\_read    | Number of bytes transacted by the read operations.                                  |
| total\_bytes\_written | Number of bytes transacted by the write operations.                                 |
| read\_64B\_ops\_rcvd  | Number of read operations performed to the physical media in 64 bytes granularity.  |
| write\_64B\_ops\_rcvd | Number of write operations performed to the physical media in 64 bytes granularity. |
| media\_read\_ops      | Number of read operations performed to the physical media.                          |
| media\_write\_ops     | Number of write operations performed to the physical media.                         |
| host\_reads           | Number of read operations received from the CPU (memory controller).                |
| host\_writes          | Number of write operations received from the CPU (memory controller).               |
| read\_hit\_ratio      | Measures the efficiency of the buffer in the read path. Range of 0.0 - 1.0.         |
| write\_hit\_ratio     | Measures the efficiency of the buffer in the write path. Range of 0.0 - 1.0.        |
| tsc\_cycles           | The number of tsc cycles during each interval.                                      |
| epoch                 | The timestamp in seconds at which the metrics are collected from DCPMM DIMMs.       |

## Example Graph

*None yet. Add one now\!*

## Dependencies

  - [libpmwapi](https://github.com/intel/intel-pmwatch)

## Caveats

  - Health metrics and performance metrics cannot be collected simultaneously.

## History

  - [5.11](Version-5.11 "wikilink") New plugin for Intel Optane DC Presistent Memory (DCPMM) added.

## See also

  - [Plugin-DCPMM-Tests](Plugin-DCPMM-Tests "wikilink")
  - [DCPMM plugin metric list](https://wiki.opnfv.org/display/fastpath/DCPMM)
  - [DCPMM plugin high level design document](https://wiki.opnfv.org/display/fastpath/Collectd+DCPMM+Plugin+HLD)
