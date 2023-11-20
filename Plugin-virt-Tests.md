This page contains tests instructions for the [virt plugin](Plugin-virt "wikilink"). This page is meant to aid in testing at release time and be a guide for developing automated tests. Please add any tests that you have run when testing this plugin.

## OPNFV Barometer

### New metrics tests

NOTE:

  - Tests cover CMT, CPU pinning info, CPU utilization, State metrics only.
  - Several tests added for interaction coverage(restarting libvirtd, disabling metrics for VM, stopping VM, etc...)
  - Added tests for MBM metric.
  - Added 'sanity' tests for other metrics: CPU cycles/instructions, cache misses/references, interface statistic, disk and memory data.
  - Added tests for disk errors, file system information and job statistics.

Test Environment details:

  - Bare Metal, Ubuntu 16.04.1 LTS
  - Kernel version: 4.4.0-43-generic

Repo/branch used:

  - collectd/ feat\_libvirt\_upstreamed

Tests precondition:

  - libvirt version used 2.4.0 (3.1.0)
  - VM is started:

<!-- end list -->

```
  $ virsh start demo
  $ root@silpixa00390838:~/orest/csv# virsh list
  Id Name State
  ----------------------------------------------------
  6 demo running
```

  - Collectd is started with csv write plugin enabled and the following libvirt configuration:

<!-- end list -->

```
  Interval 2
  LoadPlugin virt
```

```
  <Plugin virt>
    Connection "qemu:///system"
    RefreshInterval 60
    # Domain "demo"
    # BlockDevice "name:device"
    # BlockDeviceFormat target
    # BlockDeviceFormatBasename false
    # InterfaceDevice "name:device"
    # IgnoreSelected false
    # HostnameFormat name
    # InterfaceFormat name
    # PluginInstanceFormat name
    Instances 1
    #ExtraStats "cpu_util disk disk_err domain_state fs_info job_stats_background pcpu perf vcpupin memory_last_update"
  </Plugin>
```

<table>
<thead>
<tr class="header">
<th><p>#</p></th>
<th><p>Test summary</p></th>
<th><p>Steps</p></th>
<th><p>Expected Result</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>1</p></td>
<td><p>Verify that virt plugin dispatches CMT metrics.</p></td>
<td><p>1. Start collectd with virt plugin and write plugin enabled(Interval is set to 1 second):</p>
<p><code>  Interval 1</code></p>
<p>2. Get cmt metric from VM.</p>
<pre><code>   $ virsh domstats demo --perf
   Domain: &#39;demo&#39;
   perf.cmt=196608
   perf.cpu_cycles=711466301
   perf.instructions=682427381</code></pre>
<p>3. Wait 10 seconds(this is done in order to catch value written by collectd)</p>
<p>4. Stop collectd</p>
<p>5. Get collectd data:</p>
<pre><code>   $ tail -f demo/virt/perf-perf_cmt-2016-12-27
   1482836073.410,229376.000000
   1482836074.408,327680.000000
   1482836075.408,425984.000000</code></pre>
<p>6. Verify that value perf.cmt=196608 is present in collectd data.</p></td>
<td><p>Since cmt performance metric is continuously changing it is complicated to catch equal values in virsh and collectd data.</p>
<p>Therefore we are verifying that perf.cmt=196608 is present in collectd data.</p></td>
</tr>
<tr class="even">
<td><p>2</p></td>
<td><p>Verify that virt plugin does not dispatch CMT metrics when CMT has been disabled in VM</p></td>
<td><p>1. Make sure that CMT metrics are dispatched by collectd:</p>
<pre><code>    $ tail -f demo/virt/perf-perf_cmt-2016-12-29
    1483023819.786,1376256.000000
    1483023821.786,1376256.000000
    1483023823.786,1376256.000000</code></pre>
<p>2. Disable CMT metric in VM:</p>
<p><code>   $ virsh perf demo --disable cmt --live</code></p>
<p>3. Verify that plugin stops dispatching cmt metrics:</p>
<pre><code>    $ tail -f demo/virt/perf-perf_cmt-2016-12-29
    1483023819.786,1376256.000000
    1483023821.786,1376256.000000
    1483023823.786,1376256.000000</code></pre></td>
<td><p>Virt plugin should stop dispatching CMT metric when CMT is dynamically disabled for VM.</p></td>
</tr>
<tr class="odd">
<td><p>3</p></td>
<td><p>Verify that virt plugin dispatches CPU pinning info metrics.</p></td>
<td><p>1. Get CPU pinnning info using virsh tool:</p>
<pre><code>    $ virsh vcpupin demo
    VCPU: CPU Affinity
    ----------------------------------
    0: 0-15</code></pre>
<p>2. Make sure that CPU pinning info metric is dispatched for all CPUs by collectd:</p>
<pre><code>    $ ls demo/virt/cpu_affinity-vcpu_0-cpu_
    cpu_affinity-vcpu_0-cpu_0-2017-01-03 cpu_affinity-vcpu_0-cpu_12-2017-01-03 cpu_affinity-vcpu_0-cpu_2-2017-01-03 cpu_affinity-vcpu_0-cpu_6-2017-01-03
    cpu_affinity-vcpu_0-cpu_10-2017-01-03 cpu_affinity-vcpu_0-cpu_13-2017-01-03 cpu_affinity-vcpu_0-cpu_3-2017-01-03 cpu_affinity-vcpu_0-cpu_7-2017-01-03
    cpu_affinity-vcpu_0-cpu_11-2017-01-03 cpu_affinity-vcpu_0-cpu_14-2017-01-03 cpu_affinity-vcpu_0-cpu_4-2017-01-03 cpu_affinity-vcpu_0-cpu_8-2017-01-03
    cpu_affinity-vcpu_0-cpu_1-2017-01-03 cpu_affinity-vcpu_0-cpu_15-2017-01-03 cpu_affinity-vcpu_0-cpu_5-2017-01-03 cpu_affinity-vcpu_0-cpu_9-2017-01-03</code></pre>
<p>3.</p>
<pre><code>  $ tail -f demo/virt/cpu_affinity-vcpu_0-cpu_0-2017-01-03
  1483439612.731,1.000000
  1483439614.729,1.000000</code></pre></td>
<td><ul>
<li>VCPU pinning info is dispatched for all CPUs:</li>
</ul>
<pre><code>  $ tail -f demo/virt/cpu_affinity-vcpu_0-cpu_0-2017-01-03
  1483439612.731,1.000000
  1483439614.729,1.000000</code></pre>
<ul>
<li>VCPU-0 is pinned to all 16 CPUs as it shown by virsh tool.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>Verify that virt plugin change CPU pinning info metric when its value is changed.</p></td>
<td><p>1. Get CPU pinning info using virsh tool:</p>
<pre><code>   $ virsh vcpupin demo
   VCPU: CPU Affinity
   ----------------------------------
   0: 0-15</code></pre>
<p>2. Make sure that pinning value for CPU-15 is equal to 1 in write collectd data:</p>
<pre><code>    $ tail -f demo/virt/cpu_affinity-vcpu_0-cpu_15-2017-01-03
    1483440114.729,1.000000
    1483440116.729,1.000000
    1483440118.729,1.000000
    1483440120.729,1.000000</code></pre>
<p>3. Change CPU pinning using virsh tool:</p>
<p><code>   $ virsh vcpupin demo --vcpu 0 --cpulist 0-14</code></p>
<p>4. Verify that CPU pinning info is changed to 0 in write collectd data:</p>
<pre><code>    $ tail -f demo/virt/cpu_affinity-vcpu_0-cpu_15-2017-01-03
    1483440132.730,1.000000
    1483440134.729,1.000000
    1483440136.729,0.000000
    1483440138.729,0.000000</code></pre></td>
<td><p>CPU pinning info is changed to 0 in collectd data when its value was changed using virsh tool.</p></td>
</tr>
<tr class="odd">
<td><p>5</p></td>
<td><p>Verify that virt plugin dispatches CPU utilization per VCPU in nanosecond format</p></td>
<td><p>1. Start collectd with virt plugin and write plugin enabled.</p>
<p>2. Get vcpu metric from VM.</p>
<p>3. Wait collectd interval time for value update.</p>
<p>4. Stop collectd and get collectd data.</p>
<p>5. Compare utilizations for all vcpu in VM.</p></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
</ul>
<pre><code>   $ virsh vcpuinfo U2
   VCPU:           0
   CPU time:       668.8s
   -
   $ tail -n2 U2/virt/virt_vcpu-0-2017-02-14
   1487092445.317,668860000000
   1487092450.319,668860000000</code></pre>
<ul>
<li>Values are equal (in seconds).</li>
</ul></td>
</tr>
<tr class="even">
<td><p>6</p></td>
<td><p>Verify that notification raised when changed Virtual Machine state .</p></td>
<td><p>1. Start VM: virsh start vm_name</p>
<p>2. Using exec plugin get notification message.</p>
<p>3. Reset VM: virsh reset vm_name</p>
<p>4. Using exec plugin get notification message.</p>
<p>5. Suspend VM: virsh suspend vm_name</p>
<p>6. Using exec plugin get notification message.</p>
<p>7. Resume VM: virsh resume vm_name</p>
<p>8. Using exec plugin get notification message.</p></td>
<td><ul>
<li>Notification message with reason: &quot;normal startup from boot&quot; appears</li>
<li>Notification message with reason: &quot;normal startup from boot&quot; appears</li>
<li>Notification message with reason: &quot;paused on user request&quot; appears</li>
<li>Notification message with reason: &quot;returned from paused state&quot; appears</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>7</p></td>
<td><p>Verify that virt plugin starts dispatching data for newly created VM within RefreshInterval.</p></td>
<td><p>1. One VM is in running state:</p>
<pre><code>    $ virsh list --all
    Id Name State
    ----------------------------------------------------
    4 demo running
    - demo1 shut off</code></pre>
<p>2. Set RefreshInterval to 10 seconds in collectd.conf:</p>
<p><code>  RefreshInterval 10</code></p>
<p>3. Start collectd and immediately start second VM.</p>
<p><code>   $ virsh start demo1</code></p>
<p>4. Make sure that data occurs after Refresh Interval.</p></td>
<td><ul>
<li>Collectd dispatches VM metrics after RefreshInterval for newly created VM.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>8</p></td>
<td><p>Verify that virt plugin stops dispatching data for deleted VM.</p></td>
<td><p>1. Two VMs are running:</p>
<pre><code>    $ virsh list
    Id Name State
    ----------------------------------------------------
    4 demo running
    5 demo1 running</code></pre>
<p>2. Set RefreshInterval to 10 seconds in collectd.conf:</p>
<p><code>   RefreshInterval 10</code></p>
<p>3. Start collectd, immediately stop second VM and remove collectd data.</p>
<p>4. Make sure that some collectd metrics are still dispatched(State metrics)</p>
<pre><code>    $ ls; virsh destroy demo1; rm -rf ./*; sleep 2; tail -f demo1/virt/domain_state-2017-01-03;
    demo demo1
    Domain demo1 destroyed</code></pre>
<pre><code>    epoch,state,reason
    1483443087.341,5.000000,2.000000
    1483443089.340,5.000000,2.000000
    1483443091.341,5.000000,2.000000
    1483443093.340,5.000000,2.000000</code></pre>
<p>5. Verify that collectd metrics stops dispatching after RefreshInterval</p></td>
<td><ul>
<li>Virt plugin stops dispatching data after VM is deleted within RefreshInterval.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>9</p></td>
<td><p>Verify that virt plugin resumes dispatching data after libvirtd has been restarted</p></td>
<td><p>1. Restart libvirtd service.</p>
<p><code>   $ systemctl restart libvirtd</code></p>
<p>2. Wait until service is restarted.</p>
<pre><code>    $ systemctl status libvirtd
    ? libvirt-bin.service - Virtualization daemon
    Loaded: loaded (/lib/systemd/system/libvirt-bin.service; enabled; vendor preset: enabled)
    Active: active (running) since Tue 2017-01-03 11:36:04 GMT; 1min 49s ago</code></pre>
<p>3. Verify that virt plugin resumes collecting metrics.</p></td>
<td><p>* Virt plugin resumes collecting metrics after libvirtd service has been restarted.</p></td>
</tr>
<tr class="even">
<td><p>10</p></td>
<td><p>Verify that virt plugin resumes dispatching data after VM has been restarted</p></td>
<td><p>1. Restart VM:</p>
<pre><code>    $ virsh destroy demo
    Domain demo destroyed</code></pre>
<pre><code>    $ virsh start demo
    Domain demo started</code></pre>
<p>2. Tail one of VM metrics(CPU total utilization):</p>
<pre><code>    root@silpixa00390838:~/orest/csv# tail -f demo/virt/percent-virt_cpu_total-2017-01-03
    1483443552.844,0.000000
    1483443554.844,0.031250</code></pre>
<p>3. Verify that virt plugin resumes collecting metrics.</p></td>
<td><ul>
<li>Virt plugin resumes collecting metrics after VM has been destroyed and started.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>11</p></td>
<td><p>Verify that libvirt plugin correctly displays CPU utilization in percent in regular mode</p></td>
<td><p>1. Start virt-top on server where VM is started</p>
<p>2. Open libvirt plugin file where CPU utilization is stored</p>
<p><code>   $ tail -f percent-virt_cpu_total-2017-01-03</code></p>
<p>3. Compare values</p>
<p>NOTE: virt-top cuts output to 1 tenth symbol, and speed of values increment is different</p></td>
<td><ul>
<li>Values are pretty similar except 0 value every 10 sec</li>
</ul>
<p>Note: In case of CPU is not loaded around zero values will be retrieved.</p></td>
</tr>
<tr class="even">
<td><p>12</p></td>
<td><p>Verify that libvirt plugin correctly displays CPU utilization in CPU load mode</p></td>
<td><p>1. Start virt-top on server where VM is started</p>
<p>2. Open libvirt plugin file where CPU utilization is stored</p>
<p><code>   tail -f percent-virt_cpu_total-2017-01-03</code></p>
<p>3. Start stress tool on VM</p>
<p><code>   stress --cpu 2 --io 1 --vm 1 --vm-bytes 128M --timeout 20s</code></p>
<p>4. Compare values NOTE: virt-top cuts output to 1 tenth symbol, and speed of values increment is different</p></td>
<td><ul>
<li>Values are pretty similar except 0 value every 10 sec</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>13</p></td>
<td><p>Verify that libvirt plugin correctly displays CPU utilization in percent upon VM restart</p></td>
<td><p>1. Start virt-top on server where VM is started</p>
<p>2. Open libvirt plugin file where CPU utilization is stored:</p>
<p><code>   tail -f percent-virt_cpu_total-2017-01-03</code></p>
<p>3. Start stress tool on VM:</p>
<p><code>   stress --cpu 2 --io 1 --vm 1 --vm-bytes 128M --timeout 60s</code></p>
<p>4. Start/Stop a VM within 60 seconds:</p>
<p><code>   virsh destroy </code><VM_name><code>; sleep 1; virsh start </code><VM_name></p>
<p>5. Compare values</p>
<p>NOTE: virt-top cuts output to 1 tenth symbol, and speed of values increment is different</p></td>
<td><p>* Values are pretty similar except 0 value every 10 sec</p></td>
</tr>
<tr class="even">
<td><p>14</p></td>
<td><p>Verify that libvirt plugin doesn't update CPU utilization if collectd is disabled</p></td>
<td><p>1. Start virt-top on server where VM is started</p>
<p>2. Open libvirt plugin file where CPU utilization is stored</p>
<p><code>   tail -f percent-virt_cpu_total-2017-01-03</code></p>
<p>3. Compare values</p>
<p>4. Stop collectd</p>
<p>5. Compare values</p>
<p>NOTE: virt-top cuts output to 1 tenth symbol, and speed of values increment is different</p></td>
<td><p>* Update of percent-virt.. file has stopped</p></td>
</tr>
<tr class="odd">
<td><p>15</p></td>
<td><p>Verify that libvirt plugin starts update CPU utilization if collectd is started</p></td>
<td><p>1.Start virt-top on server where VM is started</p>
<p>2. Open libvirt plugin file where CPU utilization is stored</p>
<p><code>   tail -f percent-virt_cpu_total-2017-01-03</code></p>
<p>3. Stop collectd</p>
<p>4. Compare values</p>
<p>5. Start collectd</p>
<p>6. Compare values NOTE: virt-top cuts output to 1 tenth symbol, and speed of values increment is different</p></td>
<td><p>* Update of percent-virt.. file has started NOTE: up to 10 sec before 1-st value appeared</p></td>
</tr>
<tr class="even">
<td><p>16</p></td>
<td><p>Verify that CPU utilization values are correct through at least 30-40 sec3</p></td>
<td><p>1. Start virt-top on server where VM is started</p>
<p>2. Open libvirt plugin file where CPU utilization is stored</p>
<p><code>   tail -f percent-virt_cpu_total-2017-01-03</code></p>
<p>3. Start stress tool on VM</p>
<p><code>   stress --cpu 2 --io 1 --vm 1 --vm-bytes 128M --timeout 40s</code></p>
<p>4. Compare values</p>
<p>NOTE: virt-top cuts output to 1 tenth symbol, and speed of values increment is different</p></td>
<td><p>* Values are pretty similar except 0 value every 10 sec</p></td>
</tr>
<tr class="odd">
<td><p>17</p></td>
<td><p>Verify libvirt collectd plugin MBM metric behavior upon enable/disable mbmt/mbml</p></td>
<td><p>1. Start collectd with virt and csv (or other write) plugin enabled, libvirt.</p>
<p>2. Start vm and enable mbmt metric. Run some activity in VM:</p>
<p><code>   stress --cpu 2 --io 1 --vm 1 --vm-bytes 128M --timeout 20s</code></p>
<p>3. Disable mbmt and enable mbml metric.</p>
<p>4. Disable mbml metric.</p>
<p>5. Enable both mbmt and mbml metric.</p></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>mbmt changes observed by write plugin and similar to perf MBM statistic.</li>
<li>mbml changes observed by write plugin and similar to perf MBM statistic.</li>
<li>Neither mbmt nor mbml metric changes observed in MBM statistic.</li>
<li>Both mbmt and mbml metric changes observed by write plugin and similar to perf MBM statistic.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>18</p></td>
<td><p>Verify libvirt collectd plugin MBM metric updates every interval time set in collectd.conf.</p></td>
<td><p>1. Start collectd with virt and csv (or other write) plugin enabled, libvirt.</p>
<p>2. Start vm and enable mbmt metric. Run some activity in VM: stress --cpu 2 --io 1 --vm 1 --vm-bytes 128M --timeout 20s</p>
<p>3. Change interval in collectd.conf. Restart collectd.</p>
<p>4. Repeat step#3 for different time intervals.</p></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>mbmt changes observed by write plugin and similar to perf MBM statistic.</li>
<li>MBM metrics updated every new interval and similar to perf MBM statistic.</li>
<li>MBM metrics updated every new interval and similar to perf MBM statistic.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>19</p></td>
<td><p>Verify MBM metric upon collectd stop/start</p></td>
<td><ol>
<li>Start collectd with virt and csv (or other write) plugin enabled, libvirt.</li>
<li>Start VM with enabled mbmt/mbml metric (run some activity in VM).</li>
<li>Stop collectd.</li>
<li>Start collectd.</li>
</ol></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic.</li>
<li>MBM metric observed by write plugin not updated, perf MBM statistic is changed.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>20</p></td>
<td><p>Verify libvirt collectd plugin MBM metric by un-/comment 'virt' in collectd.conf</p></td>
<td><ol>
<li>Start collectd with virt and csv (or other write) plugin enabled, libvirt.</li>
<li>Start VM with enabled mbmt/mbml metric (run some activity in VM).</li>
<li>Comment 'Loadplugin virt' line in collectd.conf. Restart collectd.</li>
<li>Uncomment 'Loadplugin virt' line in collectd.conf. Restart collectd.</li>
<li>Comment out '<Plugin virt>'.</li>
<li>Uncomment out '<Plugin virt>'.</li>
</ol></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic.</li>
<li>MBM metric observed by write plugin not updated, perf MBM statistic is changed.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic (default values are taken?).</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>21</p></td>
<td><p>Verify MBM metric after libvirt service restart</p></td>
<td><ol>
<li>Start collectd with virt and csv (or other write) plugin enabled, libvirt.</li>
<li>Start VM with enabled mbmt/mbml metric (run some activity in VM).</li>
<li>Stop libvirtd.</li>
<li>Start libvirtd.</li>
</ol></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic.</li>
<li>MBM metric observed by write plugin not updated, perf MBM statistic is changed.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>22</p></td>
<td><p>Verify MBM metric after VM start/destroy</p></td>
<td><ol>
<li>Start collectd with virt and csv (or other write) plugin enabled, libvirt.</li>
<li>Start VM with enabled mbmt/mbml metric (run some activity in VM).</li>
<li>Destroy (stop) VM.</li>
<li>Start VM.</li>
</ol></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>MBM metric changes observed by write plugin and similar to perf MBM statistic.</li>
<li>MBM metric observed by write plugin not updated.</li>
<li>MBM metric changes observed by write plugin and similar to perf MBM statistic.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>23</p></td>
<td><p>Verify libvirt collectd plugin MBM metric from two VMs</p></td>
<td><ol>
<li>Start collectd with virt and csv (or other write) plugin enabled, libvirt.</li>
<li>Start two VMs with enabled mbmt/mbml metric (run some activity in VM).</li>
<li>Run stress test on both VM's.</li>
</ol></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic for both VM's.</li>
<li>MBM changes observed by write plugin and similar to perf MBM statistic for both VM's.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>24</p></td>
<td><p>Verify MBM metric after VM reboot, suspend, resume</p></td>
<td><ol>
<li>Start collectd with virt and csv (or other write) plugin enabled, libvirt.</li>
<li>Start VM with enabled mbmt/mbml metric (run some activity in VM).</li>
<li>Reboot VM (virsh reboot <domain name>).</li>
<li>Suspend/resume VM (virsh suspend/resume <domain name>).</li>
</ol></td>
<td><ul>
<li>Collectd, libvirt are running.</li>
<li>MBM metric changes observed by write plugin and similar to perf MBM statistic.</li>
<li>MBM metric observed by write plugin not updated.</li>
<li>MBM metric changes observed by write plugin and similar to perf MBM statistic.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>25</p></td>
<td><p>Verify zero disk errors are collected by virt plugin</p></td>
<td><p>1. Start collectd with virt and wirte plugin enabled in collectd.conf.</p>
<p><code>  ExtraStats &quot;disk_err&quot;</code></p>
<p>2. Start VM</p>
<p>3. Get disk errors information using virsh tool and make sure no errors are present:</p>
<p><code>  $ virsh domblkerror silvixa00398939a</code></p>
<p>4. Start parsing syslog and make sure that plugin reportd zero disk errors. 5. Verify that plugin does not collectd any errors.</p></td>
<td><p>* Plugin does not collectd any errors and syslog shows that zero disk errors are reported by collectd.</p></td>
</tr>
<tr class="even">
<td><p>26</p></td>
<td><p>Verify file system information reported by collectd corresponds to actual values of VM.</p></td>
<td><p>1. Start collectd with virt and write plugin enabled in collectd.conf.</p>
<p><code>   ExtraStats &quot;fs_info&quot;</code></p>
<p>2. Make sure that exec plugin is enabled for capturing collectd notifications. exec_script:</p>
<pre><code>    #!/bin/bash
    rm -f /home/test/notifications
    while read x y
    do
    echo $x$y &gt;&gt; /home/test/notifications
    done</code></pre>
<p>collectd.conf for exec:</p>
<pre><code>    &lt;Plugin exec&gt;
    Exec &quot;test:test&quot; &quot;/home/test/exec_notification&quot;
    NotificationExec &quot;test:test&quot; &quot;/home/test/exec_notification&quot;
    &lt;/Plugin&gt;</code></pre>
<p>3. Get file system information using virsh utility:</p>
<pre><code>    virsh domfsinfo silvixa00398939a
    Mountpoint Name Type Target
    -------------------------------------------------------------------
    / sda1 ext4 hda</code></pre>
<p>4. Get Notification data reported by collectd:</p>
<pre><code>    Severity:OKAY
    Time:1490705042.261
    Host:silvixa00398939a
    Plugin:virt
    Type:file_system
    mountpoint:/
    name:sda1
    fstype:ext4
    ndevAlias:1
    devAlias:hda</code></pre>
<p><code>   Filesystem information</code></p>
<p>5. Verify that notification data corresponds to data retrieved by virsh utility.</p></td>
<td><p>Notification data corresponds to data retrieved by virsh utility.</p></td>
</tr>
<tr class="odd">
<td><p>27</p></td>
<td><p>Verify job statistic is reported by virt plugin.</p></td>
<td><p>1. Start collectd with virt and write plugin enabled in collectd.conf.</p>
<p>2. Set collectd read interval to 0.5 second in order to catch job statistics before VM exits.</p>
<p>3. Make sure that VM is in running state.</p>
<p>4. Perform virsh managedsave command and get job stat information using virsh in parallel.</p>
<p><code>  $ virsh managedsave silvixa00398939a --bypass-cache&amp;</code></p>
<p><code>  for x in range{1..20}; do virsh domjobinfo silvixa00398939a; sleep 0.5; done</code></p>
<p>5. Make sure that job information reported by collectd corresponds to values retrieved by virsh utility.</p></td>
<td><p>* Job information reported by collectd corresponds to values retrieved by virsh utility.</p></td>
</tr>
</tbody>
</table>

### Sanity tests

Test preconditions:

  - Configured write, virt plugins in collectd.conf.
  - Libvirtd, collectd services are running.
  - perf metrics are enabled (either during VM definition or later on running VM).

<table>
<thead>
<tr class="header">
<th><p>#</p></th>
<th><p>Test summary</p></th>
<th><p>Steps</p></th>
<th><p>Expected Result</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>1</p></td>
<td><p>Verify CPU cycles/instructions upon enable/disable of perf.</p></td>
<td><p>1. Get CPU cycles metric from VM.</p>
<pre><code>   $ virsh domstats U2 --perf | grep -e cpu_cycles
     perf.cpu_cycles=3304247062191</code></pre>
<p>2. Compare CPU cycles values from virsh and write plugin (CSV).</p>
<p>3. Disable CPU cycles</p>
<p><code>   $ virsh perf U2 --disable cpu_cycles</code></p>
<p>4. Enable CPU cycles metric</p>
<p><code>   $ virsh perf U2 --enable cpu_cycles</code></p>
<p>5. Repeat same for CPU instructions metric.</p></td>
<td><ul>
<li>CPU cycles metric retrieved.</li>
<li>CPU cycles metric is similar.</li>
<li>CPU cycles metric is not updated by write plugin.</li>
<li>CPU cycles metric is similar.</li>
<li>Same as above for CPU instructions metric.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>2</p></td>
<td><p>Verify CPU cycles/instructions upon collectd start/stop, change interval.</p></td>
<td><p>1. Get CPU metrics from VM and collectd write plugin.</p>
<p>2. Stop collectd. Get CPU metrics from VM and collectd write plugin.</p>
<p>3. Start collectd. Get CPU metrics from VM and collectd write plugin.</p>
<p>4. Change interval in range 10-60 seconds (restart collectd).</p>
<p>5. Get CPU metrics from VM and collectd write plugin.</p></td>
<td><ul>
<li>CPU cycles and instructions are updated and similar.</li>
<li>CPU cycles and instructions are not updated.</li>
<li>CPU cycles and instructions are updated and similar.</li>
<li>CPU cycles and instructions are updated every interval set.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>3</p></td>
<td><p>Verify CPU cycles/instructions upon libvirtd start/stop, VM start/destroy.</p></td>
<td><p>1. Get CPU metrics from VM and collectd write plugin.</p>
<p>2. Stop libvirtd. Get CPU metrics from VM and collectd write plugin.</p>
<p>3. Start libvirtd. Get CPU metrics from VM and collectd write plugin.</p>
<p>4. Stop VM</p>
<p><code>   $ virsh destroy </code><vm></p>
<p>5. Start VM</p>
<p><code>   $ virsh start </code><vm></p></td>
<td><ul>
<li>CPU cycles and instructions are updated and similar.</li>
<li>Metric cannot be retrieved from VM.</li>
<li>CPU cycles and instructions are updated and similar.</li>
<li>Metric cannot be retrieved from VM.</li>
<li>CPU cycles and instructions are updated and similar.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>Verify cache misses/references upon enable/disable of perf.</p></td>
<td><p>1. Get cache misses metric from VM.</p>
<pre><code>      $ virsh domstats U2 --perf | grep -e cache_misses
      perf.cache_misses=36683</code></pre>
<p>2. Compare cache misses values from virsh and write plugin (CSV).</p>
<pre><code>      tail -n1 U2/virt/perf-perf_cache_misses-2017-02-15
      1487151170.074,36389.000000</code></pre>
<p>3. Disable cache misses</p>
<p><code>   $ virsh perf U2 --disable cache_misses</code></p>
<p>4. Enable cache misses metric</p>
<p><code>   $ virsh perf U2 --enable cache_misses</code></p>
<p>5. Repeat same for cache references metric.</p></td>
<td><ul>
<li>Cache misses metric retrieved.</li>
<li>Cache misses metric is similar.</li>
<li>Cache misses metric is not updated by write plugin.</li>
<li>Cache misses metric is similar.</li>
<li>Same as above for cache references metric:</li>
</ul>
<pre><code>    perf.cache_references=1815957
    1487151170.074,1795347.000000</code></pre></td>
</tr>
<tr class="odd">
<td><p>5</p></td>
<td><p>Verify cache misses/references upon collectd start/stop, change interval.</p></td>
<td><p>1. Get cache metrics from VM and collectd write plugin.</p>
<p>2. Stop collectd. Get cache metrics from VM and collectd write plugin.</p>
<p>3. Start collectd. Get cache metrics from VM and collectd write plugin.</p>
<p>4. Change interval in range 10-60 seconds (restart collectd).</p>
<p>5. Get cache metrics from VM and collectd write plugin.</p></td>
<td><ul>
<li>Cache misses/references are updated and similar.</li>
<li>Cache misses/references are not updated.</li>
<li>Cache misses/references are updated and similar.</li>
<li>Cache misses/references are updated every interval set.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>6</p></td>
<td><p>Verify cache misses/references upon libvirtd start/stop, VM start/destroy.</p></td>
<td><p>1. Get cache metrics from VM and collectd write plugin.</p>
<p>2. Stop libvirtd. Get cache metrics from VM and collectd write plugin.</p>
<p>3. Start libvirtd. Get cache metrics from VM and collectd write plugin.</p>
<p>4. Stop VM</p>
<p><code>   $ virsh destroy </code><vm></p>
<p>5. Start VM</p>
<p><code>   $ virsh start </code><vm></p></td>
<td><ul>
<li>Cache misses/references are updated and similar.</li>
<li>Metric cannot be retrieved from VM.</li>
<li>Cache misses/references are updated and similar.</li>
<li>Metric cannot be retrieved from VM.</li>
<li>Cache misses/references are updated and similar.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>7</p></td>
<td><p>Verify disk metrics upon collectd start/stop, change interval.</p></td>
<td><p>1. Get disk number of operations/bytes read/write metrics from VM and collectd write plugin.</p>
<pre><code>    virsh domblkstat --human Ubuntu-QA had [ | grep -e operations -e bytes]
    tail -n4 disk_octets-hda-2017-02-15
    tail -n4 disk_ops-hda-2017-02-15</code></pre>
<p>2. Stop collectd. Get disk metrics from VM and collectd write plugin.</p>
<p>3. Start collectd. Get disk metrics from VM and collectd write plugin.</p>
<p>4. Change interval in range 10-60 seconds. Get disk metrics from VM and collectd write plugin.</p></td>
<td><ul>
<li>Disk operations/bytes are updated and similar.</li>
<li>Disk operations/bytes are not updated.</li>
<li>Disk operations/bytes are updated and similar.</li>
<li>Disk operations/bytes are updated every interval set.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>8</p></td>
<td><p>Verify disk metrics upon libvirtd start/stop, VM start/destroy.</p></td>
<td><p>1. Get disk number of operations/bytes read/write metrics from VM and collectd write plugin.</p>
<p>2. Stop libvirtd. Get disk metrics from VM and collectd write plugin.</p>
<p>3. Start libvirtd. Get disk metrics from VM and collectd write plugin.</p>
<p>4. Stop VM</p>
<p><code>   $ virsh destroy </code><vm></p>
<p>5. Start VM</p>
<p><code>   $ virsh start </code><vm></p></td>
<td><ul>
<li>Disk operations/bytes are updated and similar.</li>
<li>Disk operations/bytes cannot be retrieved from VM.</li>
<li>Disk operations/bytes are updated and similar.</li>
<li>Disk operations/bytes cannot be retrieved from VM.</li>
<li>Disk operations/bytes are updated and similar.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>9</p></td>
<td><p>Verify interface metrics upon collectd start/stop, change interval.</p></td>
<td><p>1. Get interface statistic from VM and collectd write plugin.</p>
<p><code>   virsh domifstat Ubuntu-QA vnet0; ls | grep if_.*vnet0 | xargs -i -t tail -n4 {}</code></p>
<p>(files are:</p>
<pre><code>    if_dropped-vnet0-2017-02-15; if_errors-vnet0-2017-02-15;
    if_octets-vnet0-2017-02-15; if_packets-vnet0-2017-02-15</code></pre>
<p>)</p>
<p>2. Stop collectd. Get interface statistic from VM and collectd write plugin.</p>
<p>3. Start collectd. Get interface statistic from VM and collectd write plugin.</p>
<p>4. Change interval in range 10-60 seconds (restart collectd).</p>
<p>5. Get interface statistic from VM and collectd write plugin.</p></td>
<td><ul>
<li>Interface statistic are updated and similar.</li>
<li>Interface statistic are not updated.</li>
<li>Interface statistic are updated and similar.</li>
<li>Interface statistic are updated every interval set.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>10</p></td>
<td><p>Verify interface metrics upon libvirtd start/stop, VM start/destroy.</p></td>
<td><p>1. Get interface statistic from VM and collectd write plugin.</p>
<p>2. Stop libvirtd. Get interface statistic from VM and collectd write plugin.</p>
<p>3. Start libvirtd. Get interface statistic from VM and collectd write plugin.</p>
<p>4. Stop VM</p>
<p><code>   $ virsh destroy </code><vm></p>
<p>5. Start VM</p>
<p><code>   $ virsh start </code><vm></p></td>
<td><ul>
<li>Interface statistic are updated and similar.</li>
<li>Interface statistic cannot be retrieved from VM.</li>
<li>Interface statistic are updated and similar.</li>
<li>Interface statistic cannot be retrieved from VM.</li>
<li>Interface statistic are updated and similar.</li>
</ul>
<pre><code>    vnet0 rx_bytes 2098
    vnet0 rx_packets 32
    vnet0 rx_errs 0
    vnet0 rx_drop 0
    vnet0 tx_bytes 1402
    vnet0 tx_packets 15
    vnet0 tx_errs 0
    vnet0 tx_drop 0
    tail -n1 if_dropped-vnet0-2017-02-15
    1487172921.637,0,0
    tail -n1 if_errors-vnet0-2017-02-15
    1487172921.637,0,0
    tail -n1 if_octets-vnet0-2017-02-15
    1487172921.637,2098,1402
    tail -n1 if_packets-vnet0-2017-02-15
    1487172921.637,32,15</code></pre></td>
</tr>
<tr class="odd">
<td><p>11</p></td>
<td><p>Verify memory metrics upon collectd start/stop, change interval.</p></td>
<td><p>1. Get memory metrics from VM and collectd write plugin.</p>
<p><code>   virsh domstats Ubuntu-QA | grep balloon ; ls | grep memory | xargs -i -t tail -n3 {}</code></p>
<p>(files are:</p>
<pre><code>   memory-actual_balloon-2017-02-15;
   memory-last_update-2017-02-15;
   memory-rss-2017-02-15;
   memory-swap_in-2017-02-15;
   memory-total-2017-02-15</code></pre>
<p>)</p>
<p>2. Stop collectd. Get memory metrics from VM and collectd write plugin.</p>
<p>3. Make changes to memory configuration</p>
<p><code>   $ virsh setmem Ubuntu-QA --size 2097152 --live</code></p>
<p>4. Start collectd. Get memory metrics from VM and collectd write plugin.</p>
<p>5. Change interval in range 10-60 seconds (restart collectd).</p>
<p>6. Get memory metrics from VM and collectd write plugin.</p></td>
<td><ul>
<li>Memory metrics are updated and similar.</li>
<li>Memory metrics are not updated.</li>
<li>Memory rss, actual metrics are updated in VM. No changes observed in write plugin.</li>
<li>Memory metrics are updated and similar.</li>
<li>Memory metrics are updated every interval set.</li>
</ul>
<p>NOTE:</p>
<ul>
<li>Maximum allowed memory is not dispatched by libvirt 3.1.0.</li>
<li>Both memory-actual_balloon and memory-total may return same value.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>12</p></td>
<td><p>Verify memory metrics upon VM start/destroy.</p></td>
<td><p>1. Get memory statistic from VM and collectd write plugin.</p>
<p>2. Stop VM</p>
<p><code>   $ virsh destroy </code><vm></p>
<p>3. Change max memory limit</p>
<p><code>   $ virsh setmaxmem Ubuntu-QA --size 4194304</code></p>
<p>4. Start VM</p>
<p><code>   $ virsh start </code><vm></p>
<p>5. Get memory statistic from VM and collectd write plugin.</p></td>
<td><ul>
<li>Memory metrics are updated and similar.</li>
<li>Memory total metrics updated in configuration but not updated by collectd write plugin.</li>
</ul>
<pre><code>    virsh domstats Ubuntu-QA | grep balloon.maximum
    Memory total metrics updated in VM and collectd write plugin.</code></pre></td>
</tr>
</tbody>
</table>

## See also

  - [Barometer test plan](https://wiki.opnfv.org/display/fastpath/Libvirt+Executed+tests)
  - [Plugin-virt](Plugin-virt "wikilink")
