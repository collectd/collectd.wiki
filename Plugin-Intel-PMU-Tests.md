This page contains tests instructions for the [Intel PMU plugin](Plugin-Intel-PMU "wikilink"). This page is meant to aid in testing at release time and be a guide for developing automated tests. Please add any tests that you have run when testing this plugin.

## OPNFV Barometer

These tests are specified by the high level design guide in Barometer. They are run manually.

<table>
<thead>
<tr class="header">
<th></th>
<th><p>Summary</p></th>
<th><p>collectd.conf</p></th>
<th><p>Steps</p></th>
<th><p>Results</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>1</p></td>
<td><p>Verify intel_pmu compilation is skipped and collectd is successfully compiled and installed when jevents is installed without cFPIC flag</p></td>
<td><p>n/a</p></td>
<td><ul>
<li>Build jevents without specifying cflag option.</li>
</ul>
<pre><code>    cd jevents
    make
    make install</code></pre>
<ul>
<li>Build collectd without --with-libjevents argument.</li>
</ul>
<pre><code>  ./build.sh
  ./configure --enable-syslog --enable-logfile --prefix=/root/orest/install --enable-debug
  make
  make install</code></pre>
<ul>
<li>Make sure that collectd installation is completed and intel_pmu compilation skipped.</li>
</ul></td>
<td><p>Collectd compilation fails and intel_pmu plugin compilation is not skipped.</p></td>
</tr>
<tr class="even">
<td><p>2</p></td>
<td><p>Verify intel_pmu compilation is not skipped and collectd is successfully compiled and installed when jevents is installed with cFPIC flag -</p></td>
<td><p>n/a</p></td>
<td><ul>
<li>Build jevents with cflag option.</li>
</ul>
<pre><code>    cd jevents
    make CFLAGS+=&#39;-fPIC&#39;
    make install CFLAGS+=&#39;-fPIC&#39;</code></pre>
<ul>
<li>Build collectd without --with-libjevents argument.</li>
</ul>
<pre><code>    ./build.sh
    ./configure --enable-syslog --enable-logfile --prefix=/root/orest/install --enable-debug
    make
    make install</code></pre>
<ul>
<li>Make sure that collectd installation is completed and intel_pmu is compiled.</li>
</ul></td>
<td><p>Collectd installation is completed and intel_pmu is compiled successfully.</p></td>
</tr>
<tr class="odd">
<td><p>3</p></td>
<td><p>Verify only HWCacheEvents is collected when related field is set to True.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Make sure that events related only to HWCacheEvents are collected.</li>
</ul></td>
<td><p>HWCacheEvents are collected.</p></td>
</tr>
<tr class="even">
<td><p>4</p></td>
<td><p>Verify only KernelPMUEvents is collected when related field is set to True.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents true
  SWEvents false
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Make sure that events related only to KernelPMUEvents are collected.</li>
</ul></td>
<td><p>KernelPMUEvents are collectd.</p></td>
</tr>
<tr class="odd">
<td><p>5</p></td>
<td><p>Verify only SWEvents is collected when related field is set to True.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents true
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Make sure that events related only to SWEvents are collected.</li>
</ul></td>
<td><p>SWEvents are collected.</p></td>
</tr>
<tr class="even">
<td><p>6</p></td>
<td><p>Verify only HWSpecificEvents is collected when related field is set to specific values.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;L2_RQSTS.CODE_RD_HIT&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Make sure that events are downloaded using pmu-tool event_download.py</li>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Make sure that events related only to HWSpecificEvents are collected.</li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td><p>7</p></td>
<td><p>Verify that all metrics are collected when all fields have enabled flags.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents true
  SWEvents true
  HWSpecificEvents &quot;L2_RQSTS.CODE_RD_HIT,L2_RQSTS.CODE_RD_MISS&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Make sure that events are downloaded using pmu-tool event_download.py</li>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
</ul></td>
<td><p>Make sure that events related to HWCacheEvents , KernelPMUEvents, SWEvents, HWSpecificEvents are collected.</p></td>
</tr>
<tr class="even">
<td><p>8</p></td>
<td><p>Verify number of counters for HWCacheEvents matches number of events defined in OPNFV metrics page.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Verify number of counters for HWCacheEvents matches number of events defined in OPNFV metrics page.</li>
</ul></td>
<td><p>Number of counters for HWCacheEvents matches number of events defined in OPNFV metrics page.</p></td>
</tr>
<tr class="odd">
<td><p>9</p></td>
<td><p>Verify number of counters for KernelPMUEvents matches number of events defined in OPNFV metrics page.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents true
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Verify number of counters for KernelPMUEvents matches number of events defined in OPNFV metrics page.</li>
</ul></td>
<td><p>Number of counters for KernelPMUEvents matches number of events defined in OPNFV metrics page.</p></td>
</tr>
<tr class="even">
<td><p>10</p></td>
<td><p>Verify number of counters for SWEvents matches number of events defined in OPNFV metrics page.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents true
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 2 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Verify number of counters for SWEvents matches number of events defined in OPNFV metrics page.</li>
</ul></td>
<td><p>Number of counters for SWEvents matches number of events defined in OPNFV metrics page. PASS</p></td>
</tr>
<tr class="odd">
<td><p>11</p></td>
<td><p>Verify that HWCacheEvents counters are incremented.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 10 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Verify counters related to HWCacheEvents are incremented.</li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td><p>12</p></td>
<td><p>Verify that KernelPMUEvents counters are incremented.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents true
  SWEvents true
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 10 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Verify counters related to KernelPMUEvents are incremented.</li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td><p>13</p></td>
<td><p>Verify that SWEvents counters are incremented.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents true
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 10 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Verify counters related to SWEvents are incremented.</li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td><p>14</p></td>
<td><p>Verify that HWSpecificEvents counters are incremented.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;L2_RQSTS.CODE_RD_HIT,L2_RQSTS.CODE_RD_MISS&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd with write plugin enabled as well.</li>
<li>Wait 10 read intervals.</li>
<li>Stop collectd</li>
<li>Get intel_pmu statistics</li>
<li>Verify counters related to HWSpecificEvents are incremented.</li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td><p>15</p></td>
<td><p>Verify values reported for HWCacheEvents are in range of actual values reported by perf tool.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd and perf tool for HWCacheEvents simultaneously.(interval is set to 1 second)</li>
<li>Wait 20 seconds.</li>
<li>Stop collectd.</li>
<li>Get last 5 values of HWCacheEvents and perf data.</li>
<li>Verify perf values are in range of collectd values.</li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td><p>16</p></td>
<td><p>Verify values reported for KernelPMUEvents are in range of actual values reported by perf tool.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents true
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd and perf tool for KernelPMUEvents simultaneously.(interval is set to 1 second)</li>
</ul>
<p><code>perf stat -A -C 1,5,20 -e </code><events><code> sleep 20</code></p>
<ul>
<li>Wait 20 seconds.</li>
<li>Stop collectd.</li>
<li>Get last 5 values of KernelPMUEvents and perf data.</li>
<li>Verify perf values are in range of collectd values.</li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td><p>17</p></td>
<td><p>Verify values reported for SWEvents are in range of actual values reported by perf tool</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents true
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd and perf tool for SWEvents simultaneously.(interval is set to 1 second)</li>
</ul>
<p><code> perf stat -A -C 1,5,20 -e </code><events><code> sleep 20</code></p>
<ul>
<li>Wait 20 seconds.</li>
<li>Stop collectd.</li>
<li>Get last 5 values of SWEvents and perf data.</li>
<li>Verify perf values are in range of collectd values.</li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td><p>18</p></td>
<td><p>Verify values reported for HWSpecificEvents are in range of actual values reported by perf tool</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;L2_RQSTS.CODE_RD_HIT,L2_RQSTS.CODE_RD_MISS&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Run collectd and perf tool for HWSpecificEvents simultaneously.(interval is set to 1 second)</li>
</ul>
<p><code> perf stat -A -C 1,5,20 -e </code><events><code> sleep 20</code></p>
<ul>
<li>Wait 20 seconds.</li>
<li>Stop collectd.</li>
<li>Get last 5 values of HWSpecificEvents and perf data.</li>
<li>Verify perf values are in range of collectd values.</li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td><p>19</p></td>
<td><p>Verify intel_pmu counters are reported per each core and per all cores</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents {}
  KernelPMUEvents {}
  SWEvents {}
  HWSpecificEvents {}
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Set HWCacheEvents to true in collectd.conf</li>
<li>Wait 10 seconds.</li>
<li>Stop collectd.</li>
<li>Verify that values are reported per core and for all cores.</li>
<li>Repeat 1-4 steps for KernelPMUEvents, SWEvents, HWSpecificEvents.</li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td><p>20</p></td>
<td><p>Verify intel_pmu counters are not reported for unsupported events per core and per all cores.</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><ul>
<li>Set HWCacheEvents to true in collectd.conf</li>
<li>Make sure that perf list doesn't have some event that is in the list of collectd events.</li>
<li>Wait 10 seconds.</li>
<li>Stop collectd.</li>
<li>Verify that unsupported events are not collected.</li>
</ul></td>
<td><p>Unsupported events are collected per all cores.</p></td>
</tr>
<tr class="odd">
<td><p>21</p></td>
<td><p>Config-less testing - invalid HWCacheEvents field</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents incorrect
  KernelPMUEvents true
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><p>Values to test = ['None', '', '1', 'incorrect']</p>
<ul>
<li>Set HWCacheEvents to incorrect value in collectd.conf</li>
<li>Start collectd</li>
<li>Verify collectd is not started.</li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td><p>22</p></td>
<td><p>Config-less testing - invalid KernelPMUEventsfield</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents invalid_value
  SWEvents false
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><p>Values to test = ['None', '', '1', 'incorrect']</p>
<ul>
<li>Set KernelPMUEvents to incorrect value in collectd.conf</li>
<li>Start collectd</li>
<li>Verify collectd is not started.</li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td><p>23</p></td>
<td><p>Config-less testing - invalid SWEventsfield</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents invalid_value
  HWSpecificEvents &quot;&quot;
 &lt;/Plugin&gt;</code></pre></td>
<td><p>Values to test = ['None', '', '1', 'incorrect']</p>
<ul>
<li>Set SWEvents to incorrect value in collectd.conf</li>
<li>Start collectd</li>
<li>Verify collectd is not started.</li>
</ul></td>
<td></td>
</tr>
<tr class="even">
<td><p>24</p></td>
<td><p>Config-less testing - invalid HWSpecificEventsfield</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents
 &lt;/Plugin&gt;</code></pre></td>
<td><p>Values to test = ['']</p>
<ul>
<li>Set HWSpecificEvents to incorrect value in collectd.conf</li>
<li>Start collectd</li>
<li>Verify collectd is not started.</li>
</ul></td>
<td></td>
</tr>
<tr class="odd">
<td><p>25</p></td>
<td><p>Config-less testing - invalid field name</p></td>
<td><pre><code> &lt;Plugin intel_pmu&gt;
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents &quot;&quot;
  IncorrectField true
 &lt;/Plugin&gt;</code></pre></td>
<td><p>Values to test = ['None', '', '1', 'true']</p>
<ul>
<li>Set invalid field name in collectd.conf</li>
<li>Start collectd</li>
<li>Verify collectd is not started.</li>
</ul></td>
<td></td>
</tr>
</tbody>
</table>

## See also

  - [Intel PMU test plan](https://wiki.opnfv.org/display/fastpath/Intel+PMU+Executed+Tests)
