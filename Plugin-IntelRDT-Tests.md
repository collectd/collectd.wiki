This page contains tests instructions for the [IntelRDT plugin](Plugin-IntelRDT "wikilink"). This page is meant to aid in testing at release time and be a guide for developing automated tests. Please add any tests that you have run when testing this plugin.

## OPNFV Barometer

### Intel\_rdt plugin tests

Test Environment details:

  - Bare Metal, U16.04
  - Kernel version: 3.13.0-96-generic

Repo/branch used:

  - collectd/master

Tests precondition:

  - Installed PQoS/Intel(R) RDT library (libpqos).
  - Installed collectd and enabled csv plugin.
  - Enable intel\_rdt plugin with default values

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
<td><p>Verify user can setup simple configuration for intel_rdt plugin.</p></td>
<td><p>1. Start collectd daemon:</p>
<p><code> $ /install_folder/sbin/collectd</code></p>
<p>2. Navigate to folder:</p>
<p><code> $ cd /var/lib/csv/hostname_folder/</code></p>
<p>3. Check that separate files for all available CPU monitoring statistic are present in folder:</p>
<p><code> $ ls /intel_rdt-0</code></p></td>
<td><ul>
<li>Folder <code>intel_rdt-0</code> is created.</li>
<li>Collectd starts, files corresponding to <code>intel_rdt</code> are created</li>
</ul></td>
</tr>
<tr class="even">
<td><p>2</p></td>
<td><p>Check user can add different group combinations for <code>intel_rdt</code> plugin.</p></td>
<td><p>1. Change configuration for <code>intel_rdt</code> plugin into <code>collectd.conf</code> file: set up Cores TestData</p>
<p>2. Start collecd deamon:</p>
<p><code> $ /install_folder/sbin/collectd</code></p>
<p>3. Navigate to folder:</p>
<p><code> $ cd var/lib/csv/hostname_folder/</code></p>
<p>4. Check that separate files for all available CPU monitoring statistic are present in appropriate folders:</p>
<p><code> $ ls /intel_rdt-Core_Group</code></p>
<p><code> TestData = [ &quot;1&quot;; &quot;0-1&quot;; &quot;5,6,7,10-12&quot;; &quot;1&quot;,&quot;2&quot;,&quot;3&quot;; &quot;0-2&quot; &quot;3,4,6&quot; &quot;8-10,12&quot;; &quot;&quot; ]</code></p></td>
<td><ul>
<li>Folders in format &quot;intel_rdt-Core_Group&quot; were created.</li>
<li>Files in format &quot;bytes-llc-YYYY-MM-DD&quot; and &quot;ips-YYYY-MM-DD&quot; were created for all TestData</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>3</p></td>
<td><p>Verify if user setup <code>intel_rdt</code> plugin using unsupported values error message appears and collectd start</p></td>
<td><p>1. Open collecd.conf file:</p>
<p><code> $ vim /install_folder/etc/collectd.conf</code></p>
<p>2. Set up Cores fielld in intel_rdt plugin section to TestData</p>
<p>3. Start collecd deamon:</p>
<p><code> $ /install_folder/sbin/collectd</code></p>
<p>4. Verify that collectd is started with appropriate intel_rdt warning.</p>
<p><code> TestData = [ &quot;*df&quot;; &quot;1, *%&quot;; &quot;0.1&quot;]</code></p></td>
<td><ul>
<li>Error raises for all TestData and collectd start</li>
</ul></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>Check new data are collected by <code>intel_rdt</code> with a defined interval</p></td>
<td><p>1. Start collectd deamon:</p>
<p><code> $ /install_folder/sbin/collectd</code></p>
<p>2. Navigate to folder</p>
<p><code> $ /lib/csv/intel_rdt-0 folder.</code></p>
<p>3. Open files with collected info</p>
<p>4. Verify that collected values were renewed and written every 10 second (default value).</p></td>
<td><ul>
<li>Every 10 second new data writes into file</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>5</p></td>
<td><p>Verify user can change interval for writing data into file</p></td>
<td><p>1. Open collectd.conf file</p>
<p><code> $ vim /install_folder/etc/collectd.conf</code></p>
<p>2. Configure <code>intel_rdt</code>:</p>
<pre><code>  &lt;LoadPlugin intel_rdt&gt;
    Interval 1
  &lt;/LoadPlugin&gt;</code></pre>
<p>3. Start collectd daemon:</p>
<p><code> $ /install_folder/sbin/collectd</code></p>
<p>4. Navigate to folder</p>
<p><code> $ /lib/csv/intel_rdt-0 folder.</code></p>
<p>5. Open files with collected info</p>
<p>6. Verify that collected values were renewed and written every second.</p></td>
<td><ul>
<li>Files in format &quot;bytes-llc-YYYY-MM-DD&quot; and &quot;ips-YYYY-MM-DD&quot; were created</li>
<li>Every second new data writes into file</li>
</ul></td>
</tr>
<tr class="even">
<td><p>6</p></td>
<td><p>Check if <code>LoadPlugin</code> section in <code>collectd.conf</code> is commented out, warning message appears</p></td>
<td><p>1. Open collectd.conf file:</p>
<p><code> $ vim /install_folder/etc/collectd.conf</code></p>
<p>2. Configure intel_rdt: Comment out</p>
<p><code> #LoadPlugin intel_rdt</code></p>
<p>3. Start collectd deamon:</p>
<p><code> $ /install_folder/sbin/collectd</code></p></td>
<td><ul>
<li>Warning message appears: &quot;Loadplugin Found a configuration for the `intel_rdtmon ' plugin, but the plugin isn't loaded or didn't register a configuration callback.&quot;</li>
<li>Collectd has started.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>7</p></td>
<td><p>Verify if Cores is empty in collectd.conf , error appears</p></td>
<td><p>1. Open collectd.conf file:</p>
<p><code> $ vim /install_folder/etc/collectd.conf</code></p>
<p>2. Configure intel_rdt: leave Cores section blank</p>
<p>3. Start collectd deamon:</p>
<p><code> $ /install_folder/sbin/collectd</code></p></td>
<td><ul>
<li>Error raises &quot;Reading the config file failed!&quot;</li>
<li>Collectd was not started</li>
</ul></td>
</tr>
<tr class="even">
<td><p>8</p></td>
<td><p>Check if Cores keyword is changed, warning message appears</p></td>
<td><p>1. Open collecd.conf file: vim /install_folder/etc/collectd.conf</p>
<p>2. Configure intel_rdt : change Cores to &quot;Core&quot;</p>
<p>3. Start collecd deamon : /install_folder/sbin/collectd</p></td>
<td><ul>
<li>Message appears : &quot;intel_rdt: Unknown configuration parameter &quot;Core&quot;&quot;.</li>
<li>Collectd have started.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>9</p></td>
<td><p>Verify if in intel_rdt section is present extra keyword with value, collectd and intel_rdt have started</p></td>
<td><p>1. Open collecd.conf file:</p>
<p><code> $ vim /install_folder/etc/collectd.conf</code></p>
<p>2. Configure intel_rdt : add extra key - value: Interval 1</p>
<p>3. Start collecd deamon :</p>
<p><code> $ /install_folder/sbin/collectd</code></p></td>
<td><ul>
<li>Intel_rdt: Unknown configuration parameter &quot;Interval&quot;.</li>
<li>Intel_rdt and collectd have started</li>
</ul></td>
</tr>
<tr class="even">
<td><p>10</p></td>
<td><p>Check if Core is used by another process (pqos), error message appears</p></td>
<td><p>1. Start pqos -m: 0 (pqos will monitored Core 0 for same parameters as intel_rdt).</p>
<p>2. Start collecd deamon : /install_folder/sbin/collectd</p></td>
<td><ul>
<li>Error starting monitoring group 0 (pqos status=3)</li>
<li>Collectd have started.</li>
</ul></td>
</tr>
</tbody>
</table>

### SNMP Intel\_rdt plugin tests

Test Environment details:

  - Bare Metal, U16.04

Tests precondition:

  - Installed PQoS/Intel(R) RDT library (libpqos).
  - Installed collectd and enabled csv plugin.
  - Enabled snmp oids for intel\_rdt plugin.

Limitations:

  - The testing platform supported only rdtLlc, rdtIpc parameters testing. So, due to platform limitation only rdtLlc, rdtIpc have been verified.
  - These tests have not been executed rdtMbmRemote, rdtMbmLocal.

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
<td><p>Compare rdt information read by SNMP and write plugin for one core group</p></td>
<td><p>1. Start collectd (default group &quot;0-2&quot;).</p>
<p>2. Read the following cache attributes on system via SNMP: rdtLlc, rdtIpc.</p>
<p>3. Verify retrieved values are equal to values written by csv plugin for one group.</p></td>
<td><ul>
<li>RdtLlc and RdtIpc values retrieved by snmpwalk is equal to values written by csv plugin for one core group.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>2</p></td>
<td><p>Compare rdt information read by SNMP and write plugin for multiple core groups</p></td>
<td><p>1. Enable monitoring all core groups in collectd and start collectd service. e.g.:Cores &quot;0&quot;, &quot;1&quot;, &quot;2&quot;, &quot;4-5&quot;.</p>
<p>2. Read the following cache attributes on system via SNMP: rdtLlc, rdtIpc.</p>
<p>3. Verify retrieved values are equal to values written by csv plugin for multiple groups.</p></td>
<td><ul>
<li>RdtLlc and RdtIpc values retrieved by snmpwalk is equal to values written by csv plugin for multiple core groups.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>3.</p></td>
<td><p>Compare rdt information read by SNMP and write plugin for all core groups</p></td>
<td><p>1. Enable monitoring all core groups in collectd and start collectd service. e.g.: Cores &quot;0-87&quot;.</p>
<p>2. Make sure that the following rdt information can be retrieved by SNMP for all core groups: rdtGroupDescr, rdtLlc, rdtIpc.</p>
<p>3. Verify retrieved values are equal to values written by csv plugin for all core groups.</p></td>
<td><ul>
<li>RdtLlc and RdtIpc values retrieved by snmpwalk is equal to values written by csv plugin for all core groups.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>Verify that rdtLlc values are not reset to zero during continuous snmpwalk for 2 time intervals</p></td>
<td><ul>
<li>Enable monitoring all core groups, decrease time interval in collectd to 4 seconds. Start collectd service.</li>
<li>Verify rdtLlc information can be retrieved by SNMP for all core groups for: rdtGroupDescr, rdtLlc, rdtIpc, rdtMbmRemote, rdtMbmLocal.</li>
<li>Verify retrieved values are equal to values written by csv plugin (rdtGroupDescr, rdtLlc, rdtIpc).</li>
</ul></td>
<td><ul>
<li>Values are retrieved for rdtGroupDescr, rdtLlc, rdtIpc, rdtMbmRemote, rdtMbmLocal by snmpwalk.</li>
<li>RdtLlc values retrieved by snmpwalk are not reset to zero and are equal to values written by csv plugin for all core groups for rdtGroupDescr, rdtLlc, rdtIpc.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>5</p></td>
<td><p>Verify that float rdtIpc values are not rounded in SNMP</p></td>
<td><p>1. Enable monitoring two core groups in collectd and start collectd service.</p>
<p>2. Verify that rdtIpc information can be retrieved by SNMP for both core groups.</p>
<p>3. Verify retrieved values are not rounded to zero.</p></td>
<td><ul>
<li>RdtIpc values retrieved by snmpwalk are not rounded to zero and are equal to values written by csv plugin.</li>
</ul></td>
</tr>
</tbody>
</table>

## See also

  - [IntelRDT plugin](Plugin-IntelRDT "wikilink")
  - [OPNFV Barometer tests](https://wiki.opnfv.org/display/fastpath/RDT+Cache+Plugin+Executed+Tests)
