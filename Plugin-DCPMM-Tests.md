This page contains tests instructions for the [DCPMM plugin](Plugin-DCPMM "wikilink"). This page is meant to aid in testing at release time and be a guide for developing automated tests. Please add any tests that you have run when testing this plugin.

## OPNFV/Barometer

These tests are specified by the high level design guide in Barometer. They are run manually.

<table>
<thead>
<tr class="header">
<th><p>#</p></th>
<th><p>Summary</p></th>
<th><p>collectd.conf</p></th>
<th><p>Steps</p></th>
<th><p>Expected result</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>1</p></td>
<td><p>Incorrect XML format in config file</p></td>
<td><pre><code>  &lt;Plugin dcp&gt;
    Interval 10.0
    CollectHealth false
    CollectPerfMetrics true
    EnableDispatchAll false
  &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Modify the XML format in collectd.conf</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd identifies the incorrect xml format and exits with the following error:</li>
</ul>
<pre><code>    Parse error in file `etc/collectd.conf&#39;, line 550 near `&lt;newline&gt;&#39;: syntax error, unexpected EOL
    yyparse returned error #1
    configfile: Cannot read file `etc/collectd.conf&#39;.
    Unable to read config file etc/collectd.conf.
    Error: Parsing the config file failed</code></pre></td>
</tr>
<tr class="even">
<td><p>2</p></td>
<td><p>Invalid input parameter value for the plugin</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval @#$
   CollectHealth false
   CollectPerfMetrics true
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Provide special characters as the input parameter</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd identifies the incorrect input value and exits with the following error:</li>
</ul>
<pre><code>    Parse error in file `etc/collectd.conf&#39;, line 551 near `&lt;newline&gt;&#39;: syntax error, unexpected EOL
    yyparse returned error #1
    configfile: Cannot read file `etc/collectd.conf&#39;.
    Unable to read config file etc/collectd.conf.
    Error: Parsing the config file failed!</code></pre></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval asd
   CollectHealth false
   CollectPerfMetrics true
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Provide string characters as the input parameter</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd identifies the incorrect input value and exits with the following error:</li>
</ul>
<pre><code>    [2019-09-06 14:14:45] dcpmm plugin: The &lt;code&gt;Interval&lt;/code&gt; option requires exactly one numeric argument.
    [2019-09-06 14:14:45] dcpmm: Failed to parse configuration parameters
    Error: Parsing the config file failed!</code></pre></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval -1.0
   CollectHealth false
   CollectPerfMetrics true
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Provide negative number as the input parameter</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd identifies the incorrect input value and exits with the following error:</li>
</ul>
<pre><code>    [2019-09-06 14:15:09] dcpmm plugin: The numeric argument of the &lt;code&gt;Interval&lt;/code&gt; option must not be negative.
    [2019-09-06 14:15:09] dcpmm: Failed to parse configuration parameters
    Error: Parsing the config file failed</code></pre></td>
</tr>
<tr class="odd">
<td><p>3</p></td>
<td><p>Invalid input parameter name for the plugin</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval 1.0
   CollectHealth false
   CollectPerfMet true
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Update “CollectPerfMetrics” to an incorrect parameter name.</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd identifies the incorrect input parameter and exits with the following error:</li>
</ul>
<pre><code>    [2019-09-06 14:36:54] dcpmm: Unkown configuration parameter CollectPerfMet.
    [2019-09-06 14:36:54] dcpmm: Failed to parse configuration parameters
    Error: Parsing the config file failed!</code></pre></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td><pre><code>  &lt;Plugin dcpmm&gt;
    Interval 1.0
    CollectHealth false
    CollectPerfMetrics true
    EnableDispatchAll false
    NewParameter true
  &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Add a new invalid parameter</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd identifies the invalid input parameter and exits with the following error:</li>
</ul>
<pre><code>    [2019-09-06 14:36:54] dcpmm: Unkown configuration parameter NewParameter.
    [2019-09-06 14:36:54] dcpmm: Failed to parse configuration parameters
    Error: Parsing the config file failed!</code></pre></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>Run dcpmm plugin with default plugin configuration and verify the output using csv plugin</p></td>
<td></td>
<td><ol>
<li>Enable dcpmm and csv plugin in collectd.conf</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>dcpmm plugin collects the memory performance metrics at the default interval (10s) and the output of the csv plugin contains output files with values for memory performance metrics and timestamp at <code>var/lib/collectd/</code><hostname><code>/</code>.</li>
<li>The csv plugin output should contain dimm-x folders. x should have the value 0 - n, n being the number of DCPMMs available in the system (each DCPMM having a corresponding folder).</li>
<li>Each dcpmm-x folder should contain the following csv files:</li>
</ul>
<pre><code>    buffer-read_hit_ratio-2019-10-31        media-media_read_ops-2019-10-31           media-total_bytes_written-2019-10-31
    buffer-write_hit_ratio-2019-10-31       media-media_write_ops-2019-10-31          media-write_64B_ops_rcvd-2019-10-31
    controller-host_reads-2019-10-31       media-read_64B_ops_rcvd-2019-10-31      timestamp-epoch-2019-10-31
    controller-host_writes-2019-10-31      media-total_bytes_read-2019-10-31           timestamp-tsc_cycles-2019-10-31</code></pre>
<ul>
<li>Each csv file should have a content similar to the following:</li>
</ul>
<pre><code>    epoch,value
    1572553302.585,395.000000
    1572553312.585,398.000000
    1572553322.585,398.000000
    1572553332.585,399.000000</code></pre></td>
</tr>
<tr class="even">
<td><p>5</p></td>
<td><p>Run dcpmm plugin to collect health information metrics and verify the output using csv plugin</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval 10.0
   CollectHealth true
   CollectPerfMetrics false
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Enable dcpmm with the following configuration and csv plugin in collectd.conf</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>dcpmm plugin collects the health information metrics at the default interval (10s) and the output of the csv plugin contains output files with values for health information metrics and timestamp at <code>var/lib/collectd/</code><hostname><code>/</code>.</li>
<li>The csv plugin output should contain dimm-x folders. x should have the value 0 - n, n being the number of DCPMMs available in the system (each DCPMM having a corresponding folder).</li>
<li>Each dcpmm-x folder should contain the following csv files:</li>
</ul>
<pre><code>    health-controller_temperature-2019-10-31  health-max_media_temperature-2019-10-31  health-power_on_time-2019-10-31
    health-health_status-2019-10-31                  health-media_temperature-2019-10-31          health-uptime-2019-10-31
    health-last_shutdown_time-2019-10-31        health-lifespan_remaining-2019-10-31           timestamp-epoch-2019-10-31
    health-max_controller_temperature-2019-10-31 health-lifespan_used-2019-10-31             timestamp-tsc_cycles-2019-10-31</code></pre>
<ul>
<li>Each csv file should have a content similar to the following:</li>
</ul>
<pre><code>    epoch,value
    1572553302.585,100.000000
    1572553312.585,100.000000
    1572553322.585,100.000000
    1572553332.585,100.000000</code></pre></td>
</tr>
<tr class="odd">
<td><p>6</p></td>
<td><p>Run dcpmm plugin with different interval than the collectd default interval and verify the output using csv plugin</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval 2.0
   CollectHealth false
   CollectPerfMetrics true
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Update dcpmm config values to match the following:</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd collectd memory performance metrics every 2 seconds and the epoch value will be 2 seconds apart in the csv plugin output.</li>
<li>Each csv file should have epoch values same as the following:</li>
</ul>
<pre><code>    epoch,value
    1572553302.585,395.000000
    1572553304.585,398.000000
    1572553306.585,398.000000
    1572553308.585,399.000000</code></pre></td>
</tr>
<tr class="even">
<td><p>7</p></td>
<td><p>Run dcpmm plugin to collect both memory performance and health information metrics and verify the output using csv plugin</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval 10.0
   CollectHealth true
   CollectPerfMetrics true
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Enable dcpmm with the following configuration and csv plugin in collectd.conf</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Simultaneous collection of memory performance and health information metrics is disabled currently and collectd proceeds to collect memory performance metrics with the following warning:</li>
</ul>
<p><code>   [2019-12-02 15:42:06] WARNING: Health info and performance metrics cannot be collected simultaneously. Continuing with performance metrics collection...</code></p></td>
</tr>
<tr class="odd">
<td><p>8</p></td>
<td><p>Run dcpmm plugin by enabling memory performance and EnableDispatchAll, and verify the output using csv plugin</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval 10.0
   CollectHealth false
   CollectPerfMetrics true
   EnableDispatchAll true
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Enable dcpmm with the following configuration and csv plugin in collectd.conf</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd collects memory performance metrics and the csv plugin will create output files for memory performance metrics. The parameter <code>EnableDispatchAll</code> is ignored in this use-case.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>9</p></td>
<td><p>Run dcpmm plugin by enabling health information metrics and <code>EnableDispatchAll</code>, and verify the output using csv plugin</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval 10.0
   CollectHealth true
   CollectPerfMetrics false
   EnableDispatchAll true
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Enable dcpmm with the following configuration and csv plugin in collectd.conf</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd collects health information metrics and the csv plugin will create output files for health information metrics. The parameter <code>EnableDispatchAll</code> is ignored in this use-case.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>10</p></td>
<td><p>Run dcpmm plugin by disabling both memory performance and health information metrics</p></td>
<td><pre><code> &lt;Plugin dcpmm&gt;
   Interval 10.0
   CollectHealth false
   CollectPerfMetrics false
   EnableDispatchAll false
 &lt;/Plugin&gt;</code></pre></td>
<td><ol>
<li>Enable dcpmm with the following configuration and csv plugin in collectd.conf</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>Collectd exits with the following error:</li>
</ul>
<pre><code>    [2019-12-02 15:42:06] dcpmm: CollectdHealth and CollectPerfMetrics are disabled. Enable atleast one.
    [2019-12-02 15:42:06] Done parsing `/root/clct/share/collectd/types.db&#39;
    Error: Parsing the config file failed!</code></pre></td>
</tr>
<tr class="even">
<td><p>11</p></td>
<td><p>Run dcpmm plugin as a normal user (without sudo or root permissions)</p></td>
<td></td>
<td><ol>
<li>Enable dcpmm plugin</li>
<li>Run collectd as a normal user</li>
</ol></td>
<td><ul>
<li>dcpmm plugin exits with the following error at the init callback but collectd continues execution with other plugins if any.</li>
</ul>
<p><code>   [2019-12-02 15:52:06] dcpmm: Failed to obtain count of Intel(R) Optane DCPMM. A common cause for this is collectd running without root privileges. Ensure that collectd is running with root privileges. Also, make sure that Intel(R) Optane DC Persistent Memory is available in the system.</code></p></td>
</tr>
<tr class="odd">
<td><p>12</p></td>
<td><p>Run dcpmm plugin on a platform without Intel Optane DC Persistent Memory availability</p></td>
<td></td>
<td><ol>
<li>Enable dcpmm plugin</li>
<li>Run collectd</li>
</ol></td>
<td><ul>
<li>dcpmm plugin exits with the following error at the init callback but collectd continues execution with other plugins if any.</li>
</ul>
<p><code>   [2019-12-02 15:52:06] dcpmm: Failed to obtain count of Intel(R) Optane DCPMM. A common cause for this is collectd running without root privileges. Ensure that collectd is running with root privileges. Also, make sure that Intel(R) Optane DC Persistent Memory is available in the system.</code></p></td>
</tr>
</tbody>
</table>

## See also

  - [DCPMM plugin](Plugin-DCPMM "wikilink")
  - [OPNFV Barometer tests](https://wiki.opnfv.org/display/fastpath/Collectd+DCPMM+Plugin+Executed+Tests)
