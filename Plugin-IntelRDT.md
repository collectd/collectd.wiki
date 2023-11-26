<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Intel RDT plugin</p></th>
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
<td><p><a href="Version-5.7" title="wikilink">5.7</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2016–2018</em> Intel Corporation, <em>Serhiy Pshyk</em> , <em>Mateusz Starzyk</em> , <em>Wojciech Andralojc</em> , <em>Michał Aleksiński</em></p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_intel_rdt">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The *intel\_rdt* plugin collects information provided by monitoring features of Intel Resource Director Technology (Intel(R) RDT) like Cache Monitoring Technology (CMT), Memory Bandwidth Monitoring (MBM), Cache Allocation Technology (CAT) and Code and Data Prioritization (CDP) Technology provide the hardware framework to monitor and control the utilization of shared resources, like last level cache, memory bandwidth. These Technologies comprise Intel’s Resource Director Technology (RDT). As multithreaded and multicore platform architectures emerge, running workloads in single-threaded, multithreaded, or complex virtual machine environment, the last level cache and memory bandwidth are key resources to manage. Intel introduces CMT, MBM, CAT and CDP to manage these various workloads across shared resources. 

<table>
<thead>
<tr class="header">
<th><p><br />
Name</p></th>
<th><p><br />
Type</p></th>
<th><p><br />
Type Instance</p></th>
<th><p><br />
Description</p></th>
<th><p><br />
Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><br />
LLC</p></td>
<td><p><br />
bytes</p></td>
<td><p><br />
llc</p></td>
<td><p><br />
last level cache occupancy (CMT)</p></td>
<td><p><br />
Existing type</p></td>
</tr>
<tr class="even">
<td><p><br />
MBL</p></td>
<td><p><br />
memory_bandwidth</p></td>
<td><p><br />
local</p></td>
<td><p><br />
the bandwidth of accessing memory associated with the local socket (MBM)</p></td>
<td><p><br />
Existing type</p></td>
</tr>
<tr class="odd">
<td><p><br />
MBR</p></td>
<td><p><br />
memory_bandwidth</p></td>
<td><p><br />
remote</p></td>
<td><p><br />
the bandwidth of accessing the remote socket (MBM)</p></td>
<td><p><br />
Existing type</p></td>
</tr>
<tr class="even">
<td><p><br />
IPC</p></td>
<td><p><br />
ipc</p></td>
<td><p><br />
</p></td>
<td><p><br />
instructions per clock</p></td>
<td><p><br />
New type introduced in types.db</p></td>
</tr>
</tbody>
</table>

For a full description of available options please refer to the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_intel_rdt) manual page.

## Synopsis

```
 <Plugin "intel_rdt">
   Cores "0-2" "3,4,6" "8-10,15"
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
The interval within which to retrieve statistics on monitored events in seconds</p></td>
<td><p><br />
Interval option is supported by collectd and is defined in <LoadPlugin> block. No additional functionality should be developed in intel_rdt plugin to support this option.</p></td>
</tr>
<tr class="even">
<td><p><br />
Cores</p></td>
<td><p><br />
Core groups definition. Monitored metrics are reported as aggregated statistics per group.</p></td>
<td><p><br />
The field is represented as list of strings with core group values. Each string represents a list of cores in a group. Allowed formats are: “0,1,2,3” “0-10,20-18” “1,3,5-8,10,0x10-12”.<br />
<br />
If an empty string is provided as value for this field default cores configuration should be applied - a separate group for each core.</p></td>
</tr>
</tbody>
</table>

## Metrics

<table>
<thead>
<tr class="header">
<th><p><br />
Metric/Feature/Input</p></th>
<th><p><br />
Name</p></th>
<th><p><br />
Date Type</p></th>
<th><p><br />
Format Example</p></th>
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
Metric</p></td>
<td><p><br />
Memory Bandwidth on Local NUMA Node</p></td>
<td><p><br />
Bytes/Second</p></td>
<td><p><br />
3934325</p></td>
<td><p><br />
Memory bandwidth utilization by the relevant CPU core on the local NUMA memory channel</p></td>
<td><p><br />
PQOS ToolSet</p></td>
<td><p><br />
Does not provide the value per process basis due to lack of resctrl fs support</p></td>
<td><p><br />
Dependent on PQOS toolset to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Memory Bandwidth on Remote NUMA Node</p></td>
<td><p><br />
Bytes/Second</p></td>
<td><p><br />
3934325</p></td>
<td><p><br />
Memory bandwidth utilization by the relevant CPU core on the remote NUMA memory channel</p></td>
<td><p><br />
PQOS ToolSet</p></td>
<td><p><br />
Does not provide the value per process basis due to lack of resctrl fs support</p></td>
<td><p><br />
Dependent on PQOS toolset to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Total Memory Bandwidth</p></td>
<td><p><br />
Bytes/Second</p></td>
<td><p><br />
3934325</p></td>
<td><p><br />
Total memory bandwidth utilized by a CPU core on local and remote NUMA memory channels</p></td>
<td><p><br />
PQOS ToolSet</p></td>
<td><p><br />
Does not provide the value per process basis due to lack of resctrl fs support</p></td>
<td><p><br />
Not part of the Collectd plugin</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
L3 Cache Occupancy</p></td>
<td><p><br />
Bytes</p></td>
<td><p><br />
45345434</p></td>
<td><p><br />
Total Last Level Cache occupancy by a CPU core</p></td>
<td><p><br />
PQOS ToolSet</p></td>
<td><p><br />
Does not provide the value per process basis due to lack of resctrl fs support</p></td>
<td><p><br />
Dependent on PQOS toolset to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Instructions Per Cycle</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Total instructions per cycle executed by a CPU core</p></td>
<td><p><br />
PQOS ToolSet</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Dependent on PQOS toolset to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Input</p></td>
<td><p><br />
Cores</p></td>
<td><p><br />
Integer Array</p></td>
<td><p><br />
[0-12] or [1,2,3]</p></td>
<td><p><br />
The list of CPU core(s) to be provided as input by the user for which the corresponding metrics are required</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Configuration input in the plugin .conf file</p></td>
</tr>
<tr class="odd">
<td><p><br />
Input</p></td>
<td><p><br />
Configuration Interval</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
1 or 10</p></td>
<td><p><br />
The interval in seconds at which the metrics need to be collectd</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Configuration input in the plugin .conf file</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Memory Bandwidth of the process on Local NUMA Node</p></td>
<td><p><br />
Bytes</p></td>
<td><p><br />
3934325</p></td>
<td><p><br />
Memory bandwidth utilization by the relevant process on the local NUMA memory channel</p></td>
<td><p><br />
resctrl fs &amp; kernel 4.14</p></td>
<td><p><br />
TBD</p></td>
<td><p><br />
Still to create Collectd PR</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Memory Bandwidth of the process on Remote NUMA Node</p></td>
<td><p><br />
Bytes</p></td>
<td><p><br />
3934325</p></td>
<td><p><br />
Memory bandwidth utilization by the relevant process on the remote NUMA memory channel</p></td>
<td><p><br />
resctrl fs &amp; kernel 4.14</p></td>
<td><p><br />
TBD</p></td>
<td><p><br />
Still to create Collectd PR</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Total Memory Bandwidth of the process</p></td>
<td><p><br />
Bytes</p></td>
<td><p><br />
3934325</p></td>
<td><p><br />
Total memory bandwidth utilized by a process on local and remote NUMA memory channels</p></td>
<td><p><br />
resctrl fs &amp; kernel 4.14</p></td>
<td><p><br />
TBD</p></td>
<td><p><br />
Still to create Collectd PR</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
L3 Cache Occupancy of the process</p></td>
<td><p><br />
Bytes</p></td>
<td><p><br />
45345434</p></td>
<td><p><br />
Total Last Level Cache occupancy by a process</p></td>
<td><p><br />
resctrl fs &amp; kernel 4.14</p></td>
<td><p><br />
TBD</p></td>
<td><p><br />
Still to create Collectd PR</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Instructions Per Cycle of the process</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Total instructions per cycle executed by a process</p></td>
<td><p><br />
resctrl fs &amp; kernel 4.14</p></td>
<td><p><br />
TBD</p></td>
<td><p><br />
Still to create Collectd PR</p></td>
</tr>
<tr class="odd">
<td><p><br />
Input</p></td>
<td><p><br />
Process List</p></td>
<td><p><br />
Array</p></td>
<td><p><br />
[qemu, pmd]</p></td>
<td><p><br />
List of processes for which metrics are to be collected</p></td>
<td><p><br />
resctrl fs &amp; kernel 4.14</p></td>
<td><p><br />
TBD</p></td>
<td><p><br />
Still to create Collectd PR</p></td>
</tr>
</tbody>
</table>

## Example graph

![rdt-llc.png](rdt-llc.png "rdt-llc.png")

## Dependencies

  - [intel-cmt-cat](https://github.com/intel/intel-cmt-cat)

## See also

  - [Plugin-IntelRDT-Tests](Plugin-IntelRDT-Tests "wikilink")
  - [Intel RDT plugin high level design document](https://wiki.opnfv.org/display/fastpath/Intel_RDT)
