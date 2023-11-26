This page contains tests instructions for the [capabilities plugin](Plugin-capabilities "wikilink"). This page is meant to aid in testing at release time and be a guide for developing automated tests. Please add any tests that you have run when testing this plugin.

## OPNFV/Barometer

<table>
<thead>
<tr class="header">
<th><p>#</p></th>
<th><p>Description</p></th>
<th><p>Test steps</p></th>
<th><p>Expected result</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>1</p></td>
<td><p>Check collectd installation procedure with capabilities enabled</p></td>
<td><ol>
<li>Build and install collectd with debug log level and capabilities plugin enabled</li>
<li>start collectd</li>
</ol></td>
<td><ul>
<li>Collectd has started</li>
<li>Capabilities plugin is loaded</li>
</ul></td>
</tr>
<tr class="even">
<td><p>2</p></td>
<td><p>Check if the plugin returns the data according to the design</p></td>
<td><ol>
<li>Build and install collectd with debug log level and capabilities plugin enabled.</li>
<li>Start collectd</li>
<li>Read the data collectd by plugin</li>
</ol>
<p><code>   $ curl localhost:9104</code></p></td>
<td><ul>
<li>HTTP GET request should result in the display of a data structure about system capabilities read from <code>dmidecode</code></li>
</ul></td>
</tr>
<tr class="odd">
<td><p>3</p></td>
<td><p>Verify if the plugin returns the data in json format</p></td>
<td><ol>
<li>Build and install collectd with debug log level and capabilities plugin enabled.</li>
<li>Start collectd</li>
<li>Read the data collectd by plugin using json formatter</li>
</ol>
<p><code>   $ curl localhost:9104 | jq type</code></p></td>
<td><ul>
<li>HTTP GET request should result in the display of a data structure about system capabilities read from <code>dmidecode</code></li>
<li><code>jq</code> should display collected data in json fomat,</li>
<li><code>jq</code> format should return answer: &quot;object&quot;</li>
</ul></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>Check if the plugin returns information from pre-selected number of DMI types ===</p></td>
<td><ol>
<li>Build and install collectd with debug log level and capabilities plugin enabled.</li>
<li>Start collectd</li>
<li>Read the data collectd by plugin using json formatter</li>
</ol>
<p><code>   $ curl localhost:9104 | jq type</code></p></td>
<td><ul>
<li>HTTP GET request should result in the display of a data structure about system capabilities read from <code>dmidecode</code>.</li>
<li>The plugin should get information from pre-selected number of DMI types:
<ul>
<li>BIOS - 0</li>
<li>System - 1</li>
<li>Baseboard - 2</li>
<li>Processor - 4</li>
<li>Cache - 7</li>
<li>Physical Memory Array - 16</li>
<li>Memory Device - 17</li>
<li>IPMI Device - 38</li>
<li>Onboard Devices Extended Information - 41</li>
</ul></li>
</ul></td>
</tr>
<tr class="odd">
<td><p>5</p></td>
<td><p>Verify if the plugin returns correct BIOS information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the BIOS information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>  $ curl localhost:9104| jq .|awk &#39;/BIOS/,/}/&#39;
  $ dmidecode | awk &#39;/type 2,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="even">
<td><p>6</p></td>
<td><p>Verify if the plugin returns correct System information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the System information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>    $ curl localhost:9104| jq .|awk &#39;/System Information/,/}/&#39;
    $ dmidecode | awk &#39;/type 1,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="odd">
<td><p>7</p></td>
<td><p>Verify if the plugin returns correct Baseboard information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the Baseboard information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>       $ curl localhost:9104| jq .|awk &#39;/&quot;BASEBOARD&quot;/,/}/&#39;
       $ dmidecode | awk &#39;/type 2,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="even">
<td><p>8</p></td>
<td><p>Verify if the plugin returns correct Processor information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the Processor information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>    $ curl localhost:9104| jq .|awk &#39;/&#39;PROCESSORS&#39;/,/}/&#39;
    $ dmidecode | awk &#39;/type 4,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="odd">
<td><p>9</p></td>
<td><p>Verify if the plugin returns correct Cache information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the Cache information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>    $ curl localhost:9104| jq .|awk &#39;/&quot;CACHE&quot;/,/&quot;PHYSICAL/&#39;
    $ dmidecode | awk &#39;/type 7,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="even">
<td><p>10</p></td>
<td><p>Verify if the plugin returns correct Physical Memory Array information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the Physical Memory Array information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>    $ curl localhost:9104| jq .|awk &#39;/&quot;PHYSICAL
    $ dmidecode | awk &#39;/type 16,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="odd">
<td><p>11</p></td>
<td><p>Verify if the plugin returns correct Memory Device information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the Memory Device information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>    $ curl localhost:9104| jq .|awk &#39;/&quot;MEMORY DEVICES&quot;/,/]/&#39;
    $ dmidecode | awk &#39;/type 17,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="even">
<td><p>12</p></td>
<td><p>Verify if the plugin returns correct IPMI Device information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the IPMI Device information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>    $ curl localhost:9104| jq .|awk &#39;/&quot;IPMI DEVICE&quot;/,/}/&#39;
    $ dmidecode | awk &#39;/type 38,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="odd">
<td><p>13</p></td>
<td><p>Verify if the plugin returns correct Onboard Devices Extended Information</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.</li>
<li>Start collectd</li>
<li>Compare if the Onboard Devices Extended information returned by the plugin is consistent with DMIDECODE output</li>
</ol>
<pre><code>    $ curl localhost:9104| jq .|awk &#39;/&quot;ONBOARD DEVICES EXTENDED INFORMATION&quot;/,/^$/&#39;
    $ dmidecode | awk &#39;/type 41,/,/^$/&#39;</code></pre></td>
<td><p>The data should be 100% consistent</p></td>
</tr>
<tr class="even">
<td><p>14</p></td>
<td><p>Check collectd behavior upon lack of 'LoadPlugin capabilities' section in the configuration file</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin , but comment <code>LoadPlugin capabilities</code></li>
<li>Start collectd</li>
</ol></td>
<td><p>Warnings are raised in collectd log file</p></td>
</tr>
<tr class="odd">
<td><p>15</p></td>
<td><p>Verify plugin behavior upon incorrect format of string configuration option</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.
<ol>
<li>Tested data formats for Host and Port field:
<ol>
<li>lack of quotes and correct address</li>
<li>empty</li>
<li>commas instead of dots in the ip address</li>
<li>random quoted string</li>
</ol></li>
</ol></li>
<li>Start collectd</li>
</ol></td>
<td><p>Respective Warnings are raised in collectd log file</p></td>
</tr>
<tr class="even">
<td><p>16</p></td>
<td><p>Verify plugin behavior upon incorrect data type instead of string in configuration option</p></td>
<td><ol>
<li>Build and install collectd with basic configuration of capabilities plugin.
<ol>
<li>Boolean - true/false</li>
<li>Integer</li>
<li>Float</li>
<li>special chars</li>
<li>null</li>
</ol></li>
<li>Start collectd</li>
</ol></td>
<td><p>Respective Warnings are raised in collectd log file</p></td>
</tr>
</tbody>
</table>

## See also

  - [capabilities plugin](Plugin-capabilities "wikilink")
  - [OPNFV Barometer tests](https://wiki.opnfv.org/display/fastpath/Capabilities+Executed+Tests)
