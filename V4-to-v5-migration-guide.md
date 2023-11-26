Since *version 5.\** is a different *major version* than *version 4.\**, some things have been changed in a backwards incompatible manner. This **migration guide** is here to help you with the transition.

## Upgrade strategy

If you use *collectd* in a client / server setup, we recommend to upgrade the server instance(s) first. This allows you to use the [v5 upgrade target](Target-v5-upgrade "wikilink") which transforms data sent by v4 clients to the new v5 layout. Once the server is running v5 and the *v5 upgrade target* you can easily upgrade the clients one by one.

This step-by-step migration suggestion assumes you have one or more dedicated *collectd* servers writing [RRD](Plugin-RRDtool "wikilink") files. The objective is to upgrade the servers and minimizing the resulting gap in the collected data.

  - If you have only *one server*:
      - Set up a second server identical to your production machine. You can use the `Forwarding` option of the [Network plugin](Plugin-Network "wikilink") or a packet filter such as *ip\_tables* to send a copy of the network traffic to your clone.
  - If you have *two or more* redundant servers:
      - Enter a downtime for one server in the monitoring and remove it from the load balancing if the server is used to create graphs. Let it still receive and handle *collectd* traffic, though.
  - On this separate server:
      - Install the v5 daemon.
      - Adapt the configuration for plugins collecting data locally. Usually this is fairly easy on central *collectd* servers.
      - Configure the [v5 upgrade target](Target-v5-upgrade "wikilink"). Usually this is as simple as adding the following block to your *collectd* configuration:

<!-- end list -->

```
 LoadPlugin target_v5upgrade
 PreCacheChain "PreCache"
 <Chain "PreCache">
   Target "v5upgrade"
 </Chain>
```

  -   - (Re)start the daemon.
      - Look for files that are no longer upgraded and rename them or split them up. Look at [\#Migrating-existing-RRD-files](#Migrating-existing-RRD-files "wikilink") for details on this. Possibly *rsync* / *scp* the RRD files and run the migration script multiple times until you are satisfied with the migrated data.

  - On your original server / For each other server:

      - Install the v5 daemon.
      - Copy the v5 config and adapt hostname / IP-addresses etc.
      - Restart the daemon.
      - *rsync* / *scp* the migrated files to get a clean data set without gaps.

## Migrating the configuration

This section details which changes you need to make to the configuration file.

### [FQDNLookup](FQDNLookup "wikilink")

The default value for *[FQDNLookup](FQDNLookup "wikilink")* has been changed. It used to be disabled by default and it's now enabled by default. You can use "`FQDNLookup false`" to configure the old default behavior. Enabling this option is recommended though.

### [Apache plugin](Plugin-Apache "wikilink")

The old configuration was suited for one webserver only. The new configuration (added in [version-4.7](version-4.7 "wikilink")) puts the same configuration options into `<Instance />` blocks.

<table>
<thead>
<tr class="header">
<th><p><span style="color: red;">Old</span></p></th>
<th><p><span style="color: green;">New</span></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code> &lt;Plugin &quot;apache&quot;&gt;

   URL &quot;&lt;nowiki&gt;http://localhost/mod_status?auto&lt;/nowiki&gt;&quot;

 &lt;/Plugin&gt;</code></pre></td>
<td><pre><code> &lt;Plugin &quot;apache&quot;&gt;
   &#39;&#39;&#39;&lt;Instance &quot;&quot;&gt;&#39;&#39;&#39;
     URL &quot;&lt;nowiki&gt;http://localhost/mod_status?auto&lt;/nowiki&gt;&quot;
   &#39;&#39;&#39;&lt;/Instance&gt;&#39;&#39;&#39;
 &lt;/Plugin&gt;</code></pre></td>
</tr>
</tbody>
</table>

The string argument of the *Instance* blocks is used as the [plugin-instance](plugin-instance "wikilink"). The example above used an empty string ("") as the instance name to get the same behavior the previous version (without *Instance* blocks) used.

Versions [4.7](Version-4.7 "wikilink") through [4.10](Version-4.10 "wikilink") included backwards compatibility code for configurations without *Instance* blocks. This code has been removed in [version-5.0](version-5.0 "wikilink").

### [HDDTemp plugin](Plugin-HDDTemp "wikilink")

The *TranslateDevicename* configuration option has been removed.

For backwards compatibility reasons, the default behavior was to translate device names such as "/dev/sda" to major and minor device numbers, e.g. "8-0". This translation could be disabled by setting *TranslateDevicename* to *false*.

The new behavior is to *not* translate device names, i.e. behave as if the option was set to *false*.

<table>
<thead>
<tr class="header">
<th><p><span style="color: red;">Old</span></p></th>
<th><p><span style="color: green;">New</span></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code> &lt;Plugin &quot;hddtemp&quot;&gt;
   … other options …
   &#39;&#39;&#39;TranslateDevicename false&#39;&#39;&#39;
 &lt;/Plugin&gt;</code></pre></td>
<td><pre><code> &lt;Plugin &quot;hddtemp&quot;&gt;
   … other options …

 &lt;/Plugin&gt;</code></pre></td>
</tr>
<tr class="even">
<td><pre><code> &lt;Plugin &quot;hddtemp&quot;&gt;
   … other options …
   &#39;&#39;&#39;TranslateDevicename true&#39;&#39;&#39;
 &lt;/Plugin&gt;</code></pre></td>
<td><pre><code> &lt;Plugin &quot;hddtemp&quot;&gt;
   … other options …

 &lt;/Plugin&gt;</code></pre>
<p>+Rename RRD files!</p></td>
</tr>
</tbody>
</table>

If you used *TranslateDevicename true* or used the default behavior, you need to move the [RRD](Plugin-RRDtool "wikilink") files or rename the data by other means. If you used the recommended setting *false*, you only need to remove this line from the config.

### [MySQL plugin](Plugin-MySQL "wikilink")

In order to support collecting information from multiple *MySQL* instances, the configuration options have been moved into `<Database />` blocks.

<table>
<thead>
<tr class="header">
<th><p><span style="color: red;">Old</span></p></th>
<th><p><span style="color: green;">New</span></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code> &lt;Plugin &quot;mysql&quot;&gt;

   Host &quot;localhost&quot;
   User &quot;username&quot;
   Password &quot;password&quot;

 &lt;/Plugin&gt;</code></pre></td>
<td><pre><code> &lt;Plugin &quot;mysql&quot;&gt;
   &#39;&#39;&#39;&lt;Database &quot;&quot;&gt;&#39;&#39;&#39;
     Host &quot;localhost&quot;
     User &quot;username&quot;
     Password &quot;password&quot;
   &#39;&#39;&#39;&lt;/Database&gt;&#39;&#39;&#39;
 &lt;/Plugin&gt;</code></pre></td>
</tr>
</tbody>
</table>

The string argument of the *Database* block is used as [plugin-instance](plugin-instance "wikilink"). The example above used an empty string ("") to mimic the old behavior.

Please note that the old behavior was to use the globally configured hostname for all values submitted by the [MySQL plugin](Plugin-MySQL "wikilink"). This changes with the *Database* blocks: When the hostname is not set, an empty string ("") or "localhost", the globally defined hostname will be used as before. If the option is set to any other string, it will be used in the dispatched data, too. You may need to rename existing data accordingly.

### [Network plugin](Plugin-Network "wikilink")

The default buffer size of the [Network plugin](Plugin-Network "wikilink") has been increased from 1024 byte to 1452 byte. If you send data from a v5 client to a v4 server, not all data sent by the client will be received, leading to gaps in the graphs.

For this and other reasons we strongly recommend to upgrade the server(s) first. If this is not an option for you, you should use the *MaxPacketSize* option (since [version-4.8](version-4.8 "wikilink")) on the server to increase the receive buffer size.

### [PostgreSQL plugin](Plugin-PostgreSQL "wikilink")

The *PostgreSQL plugin* has been changed so its configuration is as close as possible to the configuration of the [DBI](Plugin-DBI "wikilink") and [Oracle plugins](Plugin-Oracle "wikilink"). The "new" configuration options are available since [version-4.6](version-4.6 "wikilink"), so chances are you are already using them. Only legacy code has been removed.

The changes are:

  - The *Query* option has been replaced by the *Statement* option.
  - The *Column* option has been replaced with *Result* blocks.
  - The *MinPGVersion* and *MaxPGVersion* options have been replaced with the *MinVersion* and *MaxVersion* options.

<table>
<thead>
<tr class="header">
<th><p><span style="color: red;">Old</span></p></th>
<th><p><span style="color: green;">New</span></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><pre><code> &lt;Plugin &quot;postgresql&quot;&gt;
   &lt;Query &quot;magic_qry&quot;&gt;
     &#39;&#39;&#39;Query&#39;&#39;&#39; &quot;SELECT magic_col FROM wizard;&quot;
     &#39;&#39;&#39;Column &quot;gauge&quot; &quot;magic_inst&quot;&#39;&#39;&#39;




   &lt;/Query&gt;
 &lt;/Plugin&gt;</code></pre></td>
<td><pre><code> &lt;Plugin &quot;postgresql&quot;&gt;
   &lt;Query &quot;magic_qry&quot;&gt;
     &#39;&#39;&#39;Statement&#39;&#39;&#39; &quot;SELECT magic_col FROM wizard;&quot;
     &#39;&#39;&#39;&lt;Result&gt;&#39;&#39;&#39;
       &#39;&#39;&#39;Type &quot;gauge&quot;&#39;&#39;&#39;
       &#39;&#39;&#39;InstancePrefix &quot;magic_inst&quot;&#39;&#39;&#39;
       &#39;&#39;&#39;ValuesFrom &quot;magic_col&quot;&#39;&#39;&#39;
     &#39;&#39;&#39;&lt;/Result&gt;&#39;&#39;&#39;
   &lt;/Query&gt;
 &lt;/Plugin&gt;</code></pre></td>
</tr>
</tbody>
</table>

## Migrating existing RRD files

The definition and use of a couple of [types](type "wikilink") has been changed, which means that the appropriate [RRD files](Plugin-RRDtool "wikilink") need to be converted.

This section lists all the changes that have been made to RRD files for reference. It is, however, *not* recommended that you migrate the RRD files “by hand”. Use the [contrib/migrate-4-5.px](https://github.com/collectd/collectd/blob/main/contrib/migrate-4-5.px) script instead. For details see [\#Migration-script](#Migration-script "wikilink") below

The changes fall into three categories:

  - Different data source name
    The convention was and is that [data-sets](data-set "wikilink") with only one [data-source](data-source "wikilink") should use the name "value" for this *data source*. This has been fixed for the following *types*:
      - `absolute`
      - `apache_bytes`
      - `apache_connections`
      - `apache_idle_workers`
      - `apache_requests`
      - `apache_scoreboard`
      - `conntrack`
      - `contextswitch`
      - `delay`
      - `entropy`
      - `file_size`
      - `frequency`
      - `frequency_offset`
      - `http_request_methods`
      - `http_requests`
      - `http_response_codes`
      - `percent`
      - `ping`
      - `records`
      - `time_dispersion`
      - `timeleft`
      - `time_offset`
      - `users`
      - `virt_cpu_total`
      - `virt_vcpu`
    You can change the *data source* name using *rrdtune(1)*:
    ``` bash
    $ rrdtool tune $FILE --data-source-rename old_name:value
    ```
  - Data source type `COUNTER` converted to `DERIVE`
    Traditionally, *collectd* supported `COUNTER` and `GAUGE` [data-sources](data-source "wikilink"). However, the `DERIVE` data source type is more appropriate in 99 % of all cases. Version 5 therefore uses `DERIVE` in all types. If you need the special behavior of `COUNTER` data sources, you will need to tune the RRD file by hand. The following is a list of affected types:
      - `apache_bytes`
      - `apache_requests`
      - `arc_counts`
      - `arc_l2_bytes`
      - `ath_stat`
      - `compression`
      - `connections`
      - `cpu`
      - `current`
      - `df`
      - `disk_merged`
      - `disk_octets`
      - `disk_ops_complex`
      - `disk_ops`
      - `disk_time`
      - `dns_answer`
      - `dns_notify`
      - `dns_octets`
      - `dns_opcode`
      - `dns_qtype`
      - `dns_query`
      - `dns_question`
      - `dns_rcode`
      - `dns_reject`
      - `dns_request`
      - `dns_resolver`
      - `dns_response`
      - `dns_transfer`
      - `dns_update`
      - `dns_zops`
      - `fork_rate`
      - `fscache_stat`
      - `http_request_methods`
      - `http_requests`
      - `http_response_codes`
      - `if_collisions`
      - `if_dropped`
      - `if_errors`
      - `if_multicast`
      - `if_octets`
      - `if_packets`
      - `if_rx_errors`
      - `if_tx_errors`
      - `io_octets`
      - `io_packets`
      - `ipt_bytes`
      - `ipt_packets`
      - `irq`
      - `memcached_command`
      - `memcached_octets`
      - `memcached_ops`
      - `mysql_commands`
      - `mysql_handler`
      - `mysql_locks`
      - `mysql_log_position`
      - `mysql_octets`
      - `nfs_procedure`
      - `nginx_requests`
      - `node_octets`
      - `node_stat`
      - `operations`
      - `pg_blks`
      - `pg_n_tup_c`
      - `pg_scan`
      - `pg_xact`
      - `protocol_counter`
      - `ps_code`
      - `ps_cputime`
      - `ps_data`
      - `ps_pagefaults`
      - `serial_octets`
      - `swap_io`
      - `virt_cpu_total`
      - `virt_vcpu`
      - `vmpage_action`
      - `vmpage_faults`
      - `vmpage_io`
    You can change the *data source* type using *rrdtune(1)*:
    ``` bash
    $ rrdtool tune $FILE --data-source-type value:DERIVE --minimum value:0 --maximum value:U
    ```
  - Multiple data sources have been split up
    A few [types](type "wikilink") have multiple *data sources* which really don't belong in the same *data set*. Sometimes, this seemed reasonable at first but proved to inflexible. The [DF plugin](Plugin-DF "wikilink") for example used one type with "used" and "free" partition space, which seems okay at first sight. If you want to collect "reserved snapshot space" or "duplicate blocks", however, this seemingly simple metric becomes a lot more complicated.
    [Version-5.0](Version-5.0 "wikilink") corrects a couple of such mistakes. Affected plugins / types are:

<table>
<thead>
<tr class="header">
<th><p><a href="Plugin-DF" title="wikilink">DF plugin</a></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>df</p></td>
</tr>
<tr class="even">
<td><p>df_complex-free</p></td>
</tr>
<tr class="odd">
<td><p><a href="Plugin-MySQL" title="wikilink">MySQL plugin</a></p></td>
</tr>
<tr class="even">
<td><p>mysql_qcache</p></td>
</tr>
<tr class="odd">
<td><p>cache_result-qcache-inserts</p></td>
</tr>
<tr class="even">
<td><p>cache_result-qcache-not_cached</p></td>
</tr>
<tr class="odd">
<td><p>cache_result-qcache-prunes</p></td>
</tr>
<tr class="even">
<td><p>cache_size-qcache</p></td>
</tr>
<tr class="odd">
<td><p>mysql_threads</p></td>
</tr>
<tr class="even">
<td><p>threads-connected</p></td>
</tr>
<tr class="odd">
<td><p>threads-cached</p></td>
</tr>
<tr class="even">
<td><p>total_threads-created</p></td>
</tr>
<tr class="odd">
<td><p><a href="Plugin-ZFS-ARC" title="wikilink">ZFS ARC plugin</a></p></td>
</tr>
<tr class="even">
<td><p>arc_counts-<em>(hits/misses)</em></p></td>
</tr>
<tr class="odd">
<td><p>cache_result-demand_metadata-<em>(hit/miss)</em></p></td>
</tr>
<tr class="even">
<td><p>cache_result-prefetch_data-<em>(hit/miss)</em></p></td>
</tr>
<tr class="odd">
<td><p>cache_result-prefetch_metadata-<em>(hit/miss)</em></p></td>
</tr>
<tr class="even">
<td><p>arc_l2_bytes</p></td>
</tr>
<tr class="odd">
<td><p>arc_l2_size</p></td>
</tr>
<tr class="even">
<td><p>arc_ratio-<em>(L1/L2)</em></p></td>
</tr>
<tr class="odd">
<td><p>arc_size<br />
<em>(only <a href="data-source" class="uri" title="wikilink">data-source</a> “current” is used.)</em></p></td>
</tr>
</tbody>
</table>

  - Plugin- / type-instance changes
    The usage of the [plugin- and type-instance](Naming-schema "wikilink") fields has not been 100 % consequent. To clean up this misuse and avoid confusion about the concept in the future, the following plugins have been changes to stick to the recommended practice:
      - The [DF plugin](Plugin-DF "wikilink") used to store the mount point in the *type instance*. It now uses the *plugin instance* instead.
      - The [Interface plugin](Plugin-Interface "wikilink") used to store the interface name in the *type instance*. It now uses the *plugin instance* instead.

### Migration script

You should use the [contrib/migrate-4-5.px](https://github.com/collectd/collectd/blob/main/contrib/migrate-4-5.px) script to convert [RRD files](Plugin-RRDtool "wikilink") to the new layout. It takes a two-stepped approach in order to let you control every aspect of the conversion:

``` bash
 # The migration script will scan your RRD directory and create
 # a shell script to do the actual conversion of files.
 contrib/migrate-4-5.px >/tmp/rrd_migrate.sh

 # Check that the generated shell script doesn't do
 # something stupid or unwanted.
 $EDITOR /tmp/rrd_migrate.sh

 # Do the actual migration by executing the shell script.
 sh /tmp/rrd_migrate.sh
```

`!!! ATTENTION !!!`

`At the time of use by me, the migrate-4-5.px from collectd-5.2.1 `
`(installed from Debian package version 5.2.1-1) does not split `
*`mysql_qcache`*` and `*`mysql_threads`*` into new types, and also does not know `
`about `*`arc_*`*` types too (which was not used by me,however).`
`Please note to this while upgrading and update script for your needs.`

## Other

### [Exec plugin](Plugin-Exec "wikilink")

Since the *Exec plugin* was written before [notifications](notification "wikilink") were introduced in *collectd*, it used to be possible to omit the [`PUTVAL` command](Plain-text-protocol "wikilink") in the output generated by scripts. This backwards compatibility has been removed, i.e. you have to add "PUTVAL " to your script's output.

### [Perl plugin](Plugin-Perl "wikilink")

  - The `plugin_flush_all` and `plugin_flush_one` functions have been removed. Use `plugin_flush` (available since [version-4.5](version-4.5 "wikilink")) instead.
  - Early versions of the *Perl plugin* expected the *type* as a separate argument to `plugin_dispatch_values`. Since [version-4.4](version-4.4 "wikilink") the preferred way to pass the type was inside the *value list* hashref. Code for the backwards compatibility has been removed.
