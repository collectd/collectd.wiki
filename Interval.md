The **Interval** configuration option is a top-level configuration option in the *collectd* config file. It controls how often registered read functions are called and with that the resolution of the collected data. By default an interval of *10 seconds* is used.

Internally, the interval is stored in the [high-resolution-time-format](high-resolution-time-format "wikilink"). The configured default resolution is available from a global variable called `interval_g`.

## General read plugins

When registering a [read-callback](read-callback "wikilink"), a plugin *may* specify an interval in which to call the function. Since the majority of plugins does not use this feature, this global default controls very many statistics.

## Via the network

When sending values to another instance using the [Network plugin](Plugin-Network "wikilink"), the interval for each value is included in the [network-protocol](network-protocol "wikilink"). Therefore, client(s) and server(s) do not need to have the same default interval configured.

## RRD files

The files created by the [RRDtool plugin](Plugin-RRDtool "wikilink") heavily depend on the interval of the value they are supposed to store. If you change the interval of a value, you have to delete the corresponding RRD file. If you change the default interval of an instance, it's probably easiest to **delete all RRD files** belonging to that host.

## Exec plugin

Scripts executed by the [Exec plugin](Plugin-Exec "wikilink") can dispatch values in arbitrary intervals. All they have to do is set the *interval* option of the [`PUTVAL` command](Plain-text-protocol#Options "wikilink") correctly. To use the default interval in those scripts, too, you can use the `COLLECTD_INTERVAL` environment variable <small>(since [version-4.9](version-4.9 "wikilink"))</small>.
