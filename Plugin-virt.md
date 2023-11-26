| **Name:**         | virt plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| **Type:**         | read                                                                                             |
| **Callbacks:**    | config, init, read, shutdown                                                                     |
| **Status:**       | supported                                                                                        |
| **FirstVersion:** | [4.3](Version-4.3 "wikilink")                                                                    |
| **Copyright:**    | *2007–2008* Red Hat Inc., *2007–2008* Florian octo Forster                                       |
| **License:**      | GPLv2                                                                                            |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_virt) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                   |

The **virt plugin** uses the virtualization API [libvirt](http://libvirt.org/), created by RedHat's [Emerging Technology group](http://et.redhat.com/), to gather statistics about virtualized guests on a system. This way, you can collect CPU, network interface and block device usage for each guest *without* installing *collectd* on the guest systems. Because the statistics are received from the hypervisor directly, this works not only with para-virtualized hosts, but with hardware virtualized machines, too.

The used *libvirt* library provides abstracted access to a number of virtualization techniques. At the moment (April 2010), the *Xen*, *Qemu* and *KVM* backends are able to provide the collected statistics.

Other statistics than the ones listed above can not be collected through this plugin. For more detailed statistics you will need to install *collectd* on each guest and use the [Network plugin](Plugin-Network "wikilink") to transmit the statistics.

The plugin can be configured to only collect specific domains, block devices or interfaces. For a full description of available options please refer to the [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_virt) manual page.

## Synopsis

The virt plugin collects statistics by using virtualization API. Metrics are gathered directly from the hypervisor on a host system, which means that collectd doesn’t have to be installed and configured on a guest system. Extended metrics can be enabled with virt plugin configuration option. Here is an example of the plugin configuration section of collectd.conf file:

```
 <Plugin "virt">
   Connection "xen:///"
   RefreshInterval 60
   #Domain "name"
   #BlockDevice "name:device"
   #InterfaceDevice "name:interface"
   #IgnoreSelected false
   HostnameFormat "name"
   ExtraStats "cpu_util disk_err domain_state fs_info job_stats_background perf vcpupin"
 </Plugin>
```

### Parameters

<table>
<thead>
<tr class="header">
<th><p><br />
Name</p></th>
<th><p><br />
Selectors</p></th>
<th><p><br />
Description</p></th>
<th><p><br />
Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><br />
ExtraStats</p></td>
<td><p><br />
disk_err<br />
<br />
domain_state<br />
<br />
fs_info<br />
<br />
job_stats_background<br />
<br />
job_stats_completed<br />
<br />
perf<br />
<br />
vcpupin</p></td>
<td><p><br />
Defines whether additional statistics should be collected. By default no extra statistics are gathered, preserving the previous behavior of the plugin.</p></td>
<td><p><br />
The argument is a space-separated list of selectors</p></td>
</tr>
</tbody>
</table>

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
Virt</p></td>
<td><p><br />
cpu_affinity</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the vcpu affinity details</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="even">
<td><p><br />
Virt</p></td>
<td><p><br />
disk_octets</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the number of read/write bytes performed on a disk partition</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="odd">
<td><p><br />
Virt</p></td>
<td><p><br />
disk_time</p></td>
<td><p><br />
Int, Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the Guest disk time</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="even">
<td><p><br />
Virt</p></td>
<td><p><br />
disk_ops</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the number of read and write requests on a disk partition</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="odd">
<td><p><br />
Virt</p></td>
<td><p><br />
if_dropped</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the number of packets dropped on vNIC interfaces</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="even">
<td><p><br />
Virt</p></td>
<td><p><br />
if_errors</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the number of errored packets on vNIC interfaces</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="odd">
<td><p><br />
Virt</p></td>
<td><p><br />
if_octets</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the number of bytes transmitted/recieved on vNIC interfaces</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="even">
<td><p><br />
Virt</p></td>
<td><p><br />
if_packets</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the total number of packets transmitted/recieved on vNIC interfaces</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="odd">
<td><p><br />
Virt</p></td>
<td><p><br />
memory-actual</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the current memory for the VM or target</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="even">
<td><p><br />
Virt</p></td>
<td><p><br />
memory-last</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the last piece of memory of a guest (memory remains after add up guest RAM, guest video RAM, and memory overhead of QEMU)</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="odd">
<td><p><br />
Virt</p></td>
<td><p><br />
memory-rss</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the resident set size memory (memory allocated to a process in RAM)</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="even">
<td><p><br />
Virt</p></td>
<td><p><br />
memory-total</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the total guest RAM</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="odd">
<td><p><br />
Virt</p></td>
<td><p><br />
percent-virt_cpu_total</p></td>
<td><p><br />
Float</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the percentage of total available CPU</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="even">
<td><p><br />
Virt</p></td>
<td><p><br />
ps_cputime</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the cpu time (Say its sum of the user time,system time and guest time). IT might be used to calculate the vCPU usage</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
<tr class="odd">
<td><p><br />
Virt</p></td>
<td><p><br />
total_requests-flush</p></td>
<td><p><br />
Int</p></td>
<td><p><br />
None</p></td>
<td><p><br />
5.8</p></td>
<td><p><br />
virt</p></td>
<td><p><br />
Gets the total flush rquests of the block device or guest</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
<td><p><br />
<br />
<br />
Gets the data from hypervisor</p></td>
</tr>
</tbody>
</table>

## Example graphs

![Example graphs of the *libvirt* plugin.](Plugin-libvirt.png "Example graphs of the libvirt plugin.")

Example graphs showing primarily (virt) cpu usage of two guests - services and webapps.

## History

This plugin was originally called *libvirt*, which caused problems with *collectd's* build system due to the `lib` prefix. It has been renamed to simply *virt* in [version-5.5](version-5.5 "wikilink").

## Dependencies

  - [libvirt](http://libvirt.org/)
  - [libxml2](http://xmlsoft.org/)

## See also

  - [Plugin-virt-Tests](Plugin-virt-Tests "wikilink")
  - [Virt extensions high level design document](https://wiki.opnfv.org/display/fastpath/Virt)
