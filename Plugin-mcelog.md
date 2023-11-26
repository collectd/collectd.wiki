<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>Mcelog plugin</p></th>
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
<td><p><em>2016–2017</em> Intel Corporation</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td><p><a href="http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_mcelog">collectd.conf(5)</a></p></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The purpose of *mcelog* plugin is to send notifications and stats relevant to Machine Check Exceptions (MCE) when they occur. The plugin leverages the mcelog Linux utility to detect that an exception has occurred. mcelog supports a client server model and does the logging and accounting of exceptions when they occur. The plugin simply leverages the client protocol of mcelog to detect when an exception has occurred. The goal of this equivalence feature is to expose Reliability, Availability and Serviceability (RAS) features metrics and events provided by the platform to higher level fault management applications. The plugin does the following:

  - Checks mcelog server liveliness, reports a failure if it’s not running or if it fails.
  - Retrieve aggregated Memory Corrected and Uncorrected Errors from the client protocol (Submit event/stat).

Mcelog must be configured to run on the platform in daemon mode and logging capabilities must be enabled. For a full description of available options please refer to the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_mcelog) manual page.

## Synopsis

```
  <Plugin mcelog>
    <Memory>
      McelogClientSocket "/var/run/mcelog-client"
      PersistentNotification false
    </Memory>
  </Plugin>
```

Will be changed after branch "feat\_mcelog\_mem\_notification\_level" is merged (default if all commented for now is socket):

```
 # <Plugin mcelog>
 #   <Memory>
 #     McelogClientSocket "/var/run/mcelog-client"
 #     PersistentNotification false
 #   </Memory>
 #   McelogLogfile "/var/log/mcelog"
 # </Plugin>
```

### Parameters

None yet

## Metrics

<table>
<thead>
<tr class="header">
<th><p><br />
Metric/Feature Name</p></th>
<th><p><br />
Date Type</p></th>
<th><p><br />
Format Example</p></th>
<th><p><br />
Internal Collectd Version</p></th>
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
Memory corrected errors</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
51522</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Number of Corrected memory errors since the system boot</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="even">
<td><p><br />
Memory corrected errors in 24 Hours</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
51522</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Number of Corrected memory errors since previous 24 hours</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="odd">
<td><p><br />
Memory Uncorrected errors</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
51522</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Number of Corrected memory errors since the system boot</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="even">
<td><p><br />
Memory Uncorrected errors in 24 Hours</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
51522</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Number of Corrected memory errors since previous 24 hours</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="odd">
<td><p><br />
Socket</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
0</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Socker number error occurred on</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="even">
<td><p><br />
Channel</p></td>
<td><p><br />
Char</p></td>
<td><p><br />
0</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Memory channel each channel represents a DIMM module</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="odd">
<td><p><br />
Memory DIMM</p></td>
<td><p><br />
Char</p></td>
<td><p><br />
B1</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Memory DIMM corresponding the memory used by the cores errors occurred on</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="even">
<td><p><br />
Memory Slot</p></td>
<td><p><br />
Char</p></td>
<td><p><br />
1</p></td>
<td><p><br />
None</p></td>
<td><p><br />
Memory slot corresponding the memory used by the cores errors occurred on</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
gets metrics from mcelog daemon.</p></td>
</tr>
<tr class="odd">
<td><p><br />
CPU ID</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
0</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
CPU ID of the cores errors occurred on. Will be added to new EDAC plugin</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Memory Page</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
0x12345</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Memory page corresponding the memory used by the cores errors occurred on. Will be added to new EDAC plugin</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="odd">
<td><p><br />
Memory Offset</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
0x0</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Memory offset in the page. Will be added to new EDAC plugin</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="even">
<td><p><br />
Memory Row</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
0x12345</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="odd">
<td><p><br />
Memory Grain</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
8</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
The byte granularity or the error grain. Will be added to new EDAC plugin</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="even">
<td><p><br />
Error Syndrome</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
0x6ce3</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Memory syndrome corresponding the memory used by the cores errors occurred on. Will be added to new EDAC plugin</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="odd">
<td><p><br />
Error Type</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Error type. Will be added to new EDAC plugin</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="even">
<td><p><br />
Error code</p></td>
<td><p><br />
Integer</p></td>
<td><p><br />
0101:0090</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Error code put out by EDAC. Will be added to new EDAC plugin</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="odd">
<td><p><br />
Logging</p></td>
<td><p><br />
Log path</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
Configurable logging path</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="even">
<td><p><br />
dimmX or rankX directory info</p></td>
<td><p><br />
Varying</p></td>
<td><p><br />
</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Expose interface files provided by sysfs through mcX/dimmX or rankX directories</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="odd">
<td><p><br />
csrowX directory info</p></td>
<td><p><br />
Varying</p></td>
<td><p><br />
</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Expose interface files provided by sysfs through mcX/csrowX directories</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Not part of Collectd. Currently available with kernel EDAC logs</p></td>
</tr>
<tr class="even">
<td><p><br />
RAS interrupts</p></td>
<td><p><br />
Count on each core</p></td>
<td><p><br />
[CoreID]:[InterruptCont]</p></td>
<td><p><br />
Future</p></td>
<td><p><br />
Expose the RAS related interrupts on cores of interest via Collectd</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Discussion open to see if this info can be exposed through the plugin.</p></td>
</tr>
</tbody>
</table>

## Example Graph

*None yet. Add one now\!*

## Dependencies

  - [mcelog](http://www.mcelog.org)

## Also See

[RAS/mcelog Plugin High Level Design](https://wiki.opnfv.org/pages/viewpage.action?pageId=13207205) [Tests Executed](https://wiki.opnfv.org/display/fastpath/Memory+RAS+Plugin+Executed+Tests)
