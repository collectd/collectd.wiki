<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Intel PMU plugin</p></th>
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
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_intel_pmu">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The *intel\_pmu plugin* collects information provided by [Linux perf](https://perf.wiki.kernel.org/index.php/Main_Page) interface which provides rich generalized abstractions over hardware specific capabilities. All events are reported on a per core basis.

Performance counters are CPU hardware registers that count hardware events such as instructions executed, cache-misses suffered, or branches mispredicted. They form a basis for profiling applications to trace dynamic control flow and identify hotspots.

For a full description of available options please refer to the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_intel_pmu) manual page.

## Synopsis

  -
    *→ See: [Plugin-Intel-PMU-Config](Plugin-Intel-PMU-Config "wikilink")*

<!-- end list -->

```
 <Plugin intel_pmu>
    ReportHardwareCacheEvents true
    ReportKernelPMUEvents true
    ReportSoftwareEvents true
    EventList "/var/cache/pmu/GenuineIntel-6-2D-core.json"
    HardwareEvents "L2_RQSTS.CODE_RD_HIT,L2_RQSTS.CODE_RD_MISS" "L2_RQSTS.ALL_CODE_RD"
    Cores "0" "1,35" "[12-17]"
    DispatchMultiPmu false
  </Plugin>
```

For a full description of available options please refer to the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_intel_pmu) manual page.

### Parameters

| Name                      | Description                                                                                                                                                                                                                                                                           | Comment                                                                                                                                                                                                                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Interval                  | The interval within which to retrieve statistics on monitored events in seconds                                                                                                                                                                                                       | Interval option is supported by collectd and is defined in <LoadPlugin> block. No additional functionality should be developed in intel\_pmu plugin to support this option.                                                                                             |
| ReportHardwareCacheEvents | Enable/disable monitoring of hardware cache events                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                         |
| ReportKernelPMUEvents     | Enable/disable monitoring of kernel PMU events                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                         |
| ReportSoftwareEvents      | Enable/disable monitoring of software vents                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                         |
| EventList                 | Path to hardware events list file for current CPU.                                                                                                                                                                                                                                    | File can be downloaded by event\_download.py script which is part of pmu-tools package.                                                                                                                                                                                 |
| HardwareEvents            | String containing comma separated list of hardware specific events to monitor                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                         |
| Cores                     | Core groups definition. Monitored metrics are reported only for configured cores. If this option is omitted all available cores are monitored. If a group is enclosed in square brackets each core is added individually to a separate group (that is statistics are not aggregated). | Allowed formats: "0,1,2,3" "0-3" "\[0-3\]"                                                                                                                                                                                                                              |
| DispatchMultiPmu          | Enable/disable dispatching of cloned multi PMU for uncore events. If disabled only total sum is dispatched as single event. If enabled separate metric is dispatched for every counter.                                                                                               | Allowed values: true or false Uncore event example: UNC\_CHA\_DIR\_LOOKUP.NO\_SNP. If enabled information about event type is added to type\_instance, e.g.: "UNC\_CHA\_DIR\_LOOKUP.NO\_SNP:type=30". It allows to distinguish between multiple counters for one event. |

## Metrics

<table>
<thead>
<tr class="header">
<th><p><br />
Metric/<br />
<br />
Feature/Input</p></th>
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
L1-dcache-loads</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for data (L1d) read accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-dcache-load-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for data (L1d) read misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-dcache-stores</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for data (L1d) writes by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-dcache-store-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for data (L1d) write misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-dcache-prefetches</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for data (L1d) prefetch accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-dcache-prefetch-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for data (L1d) prefetch misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-icache-loads</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for instructions (L1i) read accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-icache-load-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for instructions (L1i) read misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-icache-prefetches</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for instructions (L1i) prefetch accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
L1-icache-prefetch-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Level 1 cache for instructions (L1i) prefetch misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
LLC-loads</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Last level cache (LLC) read accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
LLC-load-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Last level cache (LLC) read misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
LLC-stores</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Last level cache (LLC) writes by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
LLC-store-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Last level cache (LLC) write misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
LLC-prefetches</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Last level cache (LLC) prefetch accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
LLC-prefetch-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Last level cache (LLC) prefetch misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
dTLB-loads</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for data (dTLB) read accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
dTLB-load-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for data (dTLB) read misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
dTLB-stores</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for data (dTLB) writes by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
dTLB-store-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for data (dTLB) write misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
dTLB-prefetches</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for data (dTLB) prefetch accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
dTLB-prefetch-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for data (dTLB) prefetch misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
iTLB-loads</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for instructions (iTLB) read accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
iTLB-load-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Translation lookaside buffer for instructions (iTLB) read misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
branch-loads</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Branch prediction unit read accesses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
branch-load-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Branch prediction unit read misses by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
cpu-cycles</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Total CPU cycles by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
instructions</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Retired instructions by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
Note: these can be affected by various issues, most notably hardware interrupt counts.</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
cache-references</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Cache accesses per CPU core. Usually this indicates Last Level Cache accesses but this may vary depending on CPU type.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
cache-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Cache read misses by a CPU core. Usually this indicates Last Level Cache misses.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
branches</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Retired branch instructions by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
branch-misses</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Mispredicted branch instructions by a CPU core</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
bus-cycles</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Bus cycles per CPU core, which can be different from total cycles.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
cpu-clock</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Reports the CPU clock, a high-resolution per-CPU timer, by a CPU core. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
task-clock</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Reports a clock count specific to the task that is running, by a CPU core. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
context-switches</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Number of context switches per CPU core. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
cpu-migrations</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Number of times the process has migrated to a new CPU, by a CPU core. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
page-faults</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Number of page faults by a CPU core. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
minor-faults</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Number of minor page faults by a CPU core. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
major-faults</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Number of major page faults by a CPU core. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
alignment-faults</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Number of alignment faults by a CPU core. These happen when unaligned memory accesses happen. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
emulation-faults</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
23734</p></td>
<td><p><br />
Number of emulation faults by a CPU core. The kernel sometimes traps on unimplemented instructions and emulates them for user space. Software event provided by the kernel.</p></td>
<td><p><br />
jevents from pmu-tools</p></td>
<td><p><br />
</p></td>
<td><p><br />
Dependent on jevents library to read the metric value</p></td>
</tr>
<tr class="odd">
<td><p><br />
Input</p></td>
<td><p><br />
Cores</p></td>
<td><p><br />
Integer Array as String</p></td>
<td><p><br />
&quot;[0-12]&quot; or &quot;1,2,3&quot;</p></td>
<td><p><br />
The list of CPU core(s) to be provided as input by the user for which the corresponding metrics are required</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Configuration input in the plugin .conf file</p></td>
</tr>
<tr class="even">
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
<tr class="odd">
<td><p><br />
Input</p></td>
<td><p><br />
Report Hardware Cache Events</p></td>
<td><p><br />
Boolean</p></td>
<td><p><br />
true/false</p></td>
<td><p><br />
Report hardware CPU cache events, list in comments</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
L1-dcache-loads, L1-dcache-load-misses, L1-dcache-stores, L1-dcache-store-misses, L1-dcache-prefetches, L1-dcache-prefetch-misses, L1-icache-loads, L1-icache-load-misses, L1-icache-prefetches, L1-icache-prefetch-misses, LLC-loads, LLC-load-misses, LLC-stores, LLC-store-misses, LLC-prefetches, LLC-prefetch-misses, dTLB-loads, dTLB-load-misses, dTLB-stores, dTLB-store-misses, dTLB-prefetches, dTLB-prefetch-misses, iTLB-loads, iTLB-load-misses, branch-loads, branch-load-misses</p></td>
</tr>
<tr class="even">
<td><p><br />
Input</p></td>
<td><p><br />
Report Kernel PMU Events</p></td>
<td><p><br />
Boolean</p></td>
<td><p><br />
true/false</p></td>
<td><p><br />
Report generalized hardware CPU events. Not all of these are available on all platforms. List in comments.</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
cpu-cycles, instructions, cache-references, cache-misses, branches, branch-misses, bus-cycles</p></td>
</tr>
<tr class="odd">
<td><p><br />
Input</p></td>
<td><p><br />
Report Software Events</p></td>
<td><p><br />
Boolean</p></td>
<td><p><br />
true/false</p></td>
<td><p><br />
Software events provided by the kernel. List in comments.</p></td>
<td><p><br />
None</p></td>
<td><p><br />
None</p></td>
<td><p><br />
cpu-clock, task-clock, context-switches, cpu-migrations, page-faults, minor-faults, major-faults, alignment-faults, emulation-faults</p></td>
</tr>
<tr class="even">
<td><p><br />
Input</p></td>
<td><p><br />
Event List</p></td>
<td><p><br />
String</p></td>
<td><p><br />
&quot;pmu-events/GenuineIntel-6-55-core.json&quot;</p></td>
<td><p><br />
Path to file with custom hardware events. The should containt description and definition for events available for given CPU type.</p></td>
<td><p><br />
None</p></td>
<td><p><br />
File should be valid for supported CPU type.</p></td>
<td><p><br />
Valid file for current CPU type can be obtained with use of event_download tool: <a href="https://raw.githubusercontent.com/andikleen/pmu-tools/master/event_download.py" class="uri">https://raw.githubusercontent.com/andikleen/pmu-tools/master/event_download.py</a></p></td>
</tr>
<tr class="odd">
<td><p><br />
Input</p></td>
<td><p><br />
Hardware Events</p></td>
<td><p><br />
String Array</p></td>
<td><p><br />
L2_RQSTS.CODE_RD_HIT,L2_RQSTS.CODE_RD_MISS</p></td>
<td><p><br />
Custom hardware events for given CPU type. Names of events must be available in &quot;Event List&quot; json file.</p></td>
<td><p><br />
event_download.py tool</p></td>
<td><p><br />
No</p></td>
<td><p><br />
If there are more events than counters, the kernel uses time multiplexing. With multiplexing, at the end of the run, the counter is scaled basing on total time enabled vs time running.</p></td>
</tr>
</tbody>
</table>

## Example graph

![Graph-pmu-instructions.png](Graph-pmu-instructions.png "Graph-pmu-instructions.png")

Instructions (counter) corresponding to perf metric PERF\_COUNT\_HW\_INSTRUCTIONS.

## History

  - *Cores* option is available since [release 5.8.1](https://collectd.org/wiki/index.php?title=Version_5.8).
  - Support for uncore multi pmu was added in [5.11](Version-5.11 "wikilink")

## Dependencies

  - [jevents](https://github.com/andikleen/pmu-tools/tree/master/jevents)

## See also

  - [Plugin-Intel-PMU-Tests](Plugin-Intel-PMU-Tests "wikilink")
  - [PMU plugin high level design document](https://wiki.opnfv.org/display/fastpath/PMU)
