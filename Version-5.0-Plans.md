**Outdated\!** [Version-5.0](Version-5.0 "wikilink") has been released and this document is left here for reference only.

The following is a list of changes which are backwards-incompatible and therefore went into the [new major release 5.0](Version-5.0 "wikilink"). This page serves the purpose to remind us what we *wanted* to change but couldn't, so that we don't forget to change it before releasing the new version.

  -
    *See also: [V4-to-v5-migration-guide](V4-to-v5-migration-guide "wikilink")*

## To Do

### Rename plugins

  - The type of the plugin should be included in the plugin names somehow. I.e. similar to the `notify_*` plugins.
      - Renaming all plugins is probably not worth it, but it would be systematic to at least rename the write plugins. Affected are the [CSV](Plugin-CSV "wikilink"), [RRDCacheD](Plugin-RRDCacheD "wikilink") and [RRDtool](Plugin-RRDtool "wikilink") plugins. Other plugins, such as the [Network plugin](Plugin-Network "wikilink"), are I/O plugins rather than write plugins. —[octo](https://github.com/octo/) 06:52, 7 January 2011 (UTC)
      - The [libvirt plugin](Plugin-virt "wikilink") causes trouble because some parts of the *autotools* assume it's a library. Maybe it should be renamed to "virt". —[octo](https://github.com/octo/) 08:53, 8 January 2011 (UTC)

## Done

### Enable [FQDNLookup](FQDNLookup "wikilink") by default

  - Make *collectd* use the *fully qualified domain name* (FQDN) by default. Currently the string returned by *gethostname(2)* is used, which is not appropriate for large setups.
      -
        ☑ Committed to [the `master` branch](https://github.com/collectd/collectd/tree/master) on May 1st. —[octo](https://github.com/octo/) 13:25, 1 May 2010 (UTC)

### [DF](Plugin-DF "wikilink") plugin

  - The df plugin currently stores the disk name in the *type-instance*, and the [Disk plugin](Plugin-Disk "wikilink") stores it in the *plugin-instance*. These should be made consistent (*plugin-instance* is the convention in other plugins).
      -
        ☑ Committed to [the `master` branch](https://github.com/collectd/collectd/tree/master) —[octo](https://github.com/octo/) 14:19, 1 May 2010 (UTC)

### [Exec](Plugin-Exec "wikilink") plugin

  - Remove support for lines that do not start with a command. Currently, `PUTVAL` is prepended to such lines.
      -
        ☑ Committed to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 07:28, 5 July 2010 (UTC)

### [HDDTemp plugin](Plugin-HDDTemp "wikilink")

  - Remove the *TranslateDevicename* and change the (default) behavior.
      -
        ☑ Committed to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 09:27, 5 July 2010 (UTC)

### [Interface](Plugin-Interface "wikilink") plugin

  - The [Interface](Plugin-Interface "wikilink") plugin currently stores the interface in the type-instance. It'd be more in line with other plugins to use the plugin-instance here.
      -
        ☑ Fixed in [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 13:51, 1 May 2010 (UTC)

### [MySQL](Plugin-MySQL "wikilink") plugin

  - Due to backwards compatibility code it's possible to omit the `<Database />` block. This legacy mode should be removed.
      -
        ☑ Committed to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 08:13, 5 July 2010 (UTC)
  - The [types](type "wikilink") used by the *MySQL plugin* are a legacy (to say the least). Break them up into files with one [data-source](data-source "wikilink") each.
      -
        ☑ The *mysql\_qcache* and *mysql\_threads* types have been broken up. Code is in [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 09:16, 5 July 2010 (UTC)
        ☑ The types themselves have also been removed from the [types.db(5)](http://collectd.org/documentation/manpages/types.db.5.shtml). —[octo](https://github.com/octo/) 07:42, 29 August 2010 (UTC)

### [Network plugin](Plugin-Network "wikilink")

  - Increase the default buffer size to *1452 bytes* (one ethernet frame minus IPv6 and UDP headers). The networking code in [the `ff/netlib` branch](https://github.com/collectd/collectd/tree/ff/netlib) already uses this default. —[octo](https://github.com/octo/) 20:48, 4 September 2010 (UTC)
      -
        ☑ Committed to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 06:40, 30 September 2010 (UTC)

### [Perl](Plugin-Perl "wikilink") plugin

  - `src/perl.c` and `bindings/perl/Collectd.pm` include various deprecated compatibility layers (look for the string "deprecated" in the source files) for earlier versions of the plugin that should be removed.
      -
        ☑ Compatibility code has been removed from `Collectd_plugin_dispatch_values`. —[octo](https://github.com/octo/) 07:52, 29 August 2010 (UTC)
        ☑ The deprecated `plugin_flush_{all,one}` functions have been removed. —[octo](https://github.com/octo/) 07:57, 29 August 2010 (UTC)

### [PostgreSQL](Plugin-PostgreSQL "wikilink") plugin

  - `src/utils_db_query.c` includes compatibility code for early versions of the [PostgreSQL](Plugin-PostgreSQL "wikilink") plugin. This code should be removed.
      -
        ☑ Commited to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 13:58, 11 August 2010 (UTC)

### [ZFS ARC plugin](Plugin-ZFS-ARC "wikilink")

  - The [types](type "wikilink") used by this plugin should be split up. Especially `arc_counts` and `arc_size` which have four [data-sources](data-source "wikilink") each and are not extensible. —[octo](https://github.com/octo/) 07:27, 30 September 2010 (UTC)
      -
        ☑ This has been changed in [the `master` branch](https://github.com/collectd/collectd/tree/master) and the [v5 upgrade target](Target-v5-upgrade "wikilink") has been extended to take care of this change. —[octo](https://github.com/octo/) 14:57, 11 November 2010 (UTC)

### Sub-second timestamps

  - Would be really good to support the sub-second timestamps ~~that I believe rrdtool now supports~~.
      - Some work has been put into this. The result can be found in [the `ff/subsecond` branch](https://github.com/collectd/collectd/tree/ff/subsecond). There are only few known places left to adapt, for example the [Python plugin](Plugin-Python "wikilink"), so any problem encountered should be reported as error. —[octo](https://github.com/octo/) 08:58, 11 November 2010 (UTC)
      - Sven has fixed the *Python plugin*. —[octo](https://github.com/octo/) 14:57, 11 November 2010 (UTC)
      - The [Network plugin](Plugin-Network "wikilink") has been changed to emit new high-resolution parts. —[octo](https://github.com/octo/) 09:04, 16 November 2010 (UTC)
  - The new time format has been documented at *[High-resolution-time-format](High-resolution-time-format "wikilink")*.
  - ☑ Merged to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 14:25, 17 November 2010 (UTC)

### [Swap plugin](Plugin-Swap "wikilink")

  - *Aurélien Reynaud* has provided a patch to change the *Swap plugin* to using `swapctl()` rather than *kstat(3)*. This provides the actual space used on-disk but changes the behavior of the plugin. The original kstat-based implementation may be interesting for the virtual memory subsystem stuff. Feedback is very welcome. The patch has been sent to the mailing list on *May 4th, 2010*.
      - ☑ Commited to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 10:14, 6 December 2010 (UTC)
  - The *kstat(3)* based code has been removed from the *Swap plugin* with the intention to reintroducing it into the [vmem plugin](Plugin-vmem "wikilink"). This hasn't been done yet, though. —[octo](https://github.com/octo/) 07:53, 2 January 2011 (UTC)

### Rename [data-sources](data-source "wikilink")

  - Ideally, all [data-sets](data-set "wikilink") should only have *one* *data source*, and the name of that data source should be "value". Especially annoying is the data set "conntrack", because its data source is named "entropy".
      -
        ☑ This has been committed to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 15:41, 5 December 2010 (UTC)

### [v5 upgrade target](Target-v5-upgrade "wikilink")

  - The **v5 upgrade target** can be used to upgrade *version 4* data to a changed *version 5* layout. For example, it ensures that the interface name is assigned to the *plugin instance* rather than the *type instance* and converts the *df* type to the *df\_complex* type.

### Migration script

  - We still need a migration script to assist the user in migrating existing RRD files, similar to the v3–v4 script [contrib/migrate-3-4.px](https://github.com/collectd/collectd/blob/main/contrib/migrate-3-4.px).
      - An initial version is available as [contrib/migrate-4-5.px](https://github.com/collectd/collectd/blob/main/contrib/migrate-4-5.px). —[octo](https://github.com/octo/) 07:47, 2 January 2011 (UTC)
      - Options parsing has been committed to the repository. —[octo](https://github.com/octo/) 09:16, 5 January 2011 (UTC)

### [Apache](Plugin-Apache "wikilink") plugin

  - Rename the plugin to “httpd”, “mod\_status” or similar, since *lighttpd* can be queried, too.
      - Won't do that now. Too much hassle for users without any real gain. —[octo](https://github.com/octo/) 06:43, 7 January 2011 (UTC)
  - Remove the legacy code for configurations without `<Instance />` blocks. Document the instance blocks properly, especially how to configure a host with an empty [plugin-instance](plugin-instance "wikilink").
      -
        ☑ Commited to [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 09:47, 27 September 2010 (UTC)

### Thresholds

  - It might be a good idea to move the threshold configuration out of the actual daemon and into a separate plugin. With the publicly available [global-cache](global-cache "wikilink") there is no benefit from keeping the threshold stuff in the daemon. Moving it to a plugin would reduce the complexity of the actual daemon, which IMHO is a good thing.
      - As a first step, a new type of callbacks for *missing* [value-lists](value-list "wikilink") has been added. The code is largely untested and available from [the `master` branch](https://github.com/collectd/collectd/tree/master). —[octo](https://github.com/octo/) 22:07, 23 November 2010 (UTC)
      - Some more work has been done on this. The code is not in a separate plugin and the documentation has been changed. It hasn't been thoroughly tested yet, though. —[octo](https://github.com/octo/) 10:33, 5 December 2010 (UTC)

\_\_NEWSECTIONLINK\_\_
