| **Name:**         | DPDK Telemetry plugin                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                      |
| **Callbacks:**    | init, read, config                                                                                        |
| **Status:**       | supported                                                                                                 |
| **FirstVersion:** | [5.11](Version-5.11 "wikilink")                                                                           |
| **Copyright:**    | *2019* Intel Corporation                                                                                  |
| **License:**      | MIT License                                                                                               |
| **Manpage:**      | [collectd-dpdk\_telemetry(5)](http://collectd.org/documentation/manpages/collectd-dpdk_telemetry.5.shtml) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                            |

The **DPDK telemetry plugin** collects interface, application and global statistics. It is used as a replacement for the dpdkstat plugin from the DPDK 19.08.

The plugin retrieves metrics from a DPDK packet forwarding application by sending the JSON formatted message via a UNIX domain socket. The DPDK telemetry component will respond with a JSON formatted reply, delivering the requested metrics. The plugin parses the JSON data, and publishes the metric values to collectd for further use.

Configuration options are documented in the [collectd-dpdk\_telemetry(5)](http://collectd.org/documentation/manpages/collectd-dpdk_telemetry.5.shtml) manual page.

## Synopsis

```
  LoadPlugin dpdk_telemetry
  <Plugin dpdk_telemetry>
    ClientSocketPath "/var/run/.client"
    DpdkSocketPath "/var/run/dpdk/rte/telemetry"
  </Plugin>
```

## Parameters

Plugin configuration:

  - The plugin is disabled by default , so it should be enabled in collectd.config file  by uncommenting the line "\#LoadPlugin dpdk\_telemetry"
  - The  plugin uses below default socket paths for the client and the server, to use configuration other than default below has to be updated in collectd.conf file

`   `**`ClientSocketPath`**` "/var/run/.client"`
`   `**`DpdkSocketPath`**` "/var/run/dpdk/rte/telemetry"`

## Metrics

**Disclaimer**: This is not a comprehensive list, this only contains the most common metrics and descriptions, The following metrics are taken from DPDK binded to a Fortville NIC, Different NIC's may show differences in these metrics and their metric names, however most NIC's will generally output similar information.

<table>
<thead>
<tr class="header">
<th><p><br />
Metric</p></th>
<th><p><br />
Data Type</p></th>
<th><p><br />
Description</p></th>
<th><p><br />
Comment</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><br />
dpdk_telemetry-empty_poll</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
The number of receive polls that l3fwd-power application did not receive any packets .</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-full_poll</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
The number of receive polls that l3fwd-power application did receive the packets.<br />
<br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-busy_percent</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
How much % is the l3fwd-power application busy in receiving the packets.</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_good_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received by the port</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_good_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted by the port</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_good_bytes</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of bytes received by the port</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_good_bytes</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of the bytes transmitted by port</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_missed_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
Number of missed errors</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
total number of errors that have been encountered for receive</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of errors the port has encountered on transmit</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_q0packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received on queue 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_q0bytes</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of bytes received on queue 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_q0errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of errors received on queue 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_q0packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted on queue 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_q0bytes</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of bytes transmitted on queue 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_q1packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted on queue 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_q1bytes</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of bytes transmitted on queue 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_q2packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted on queue 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_q2bytes</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of bytes transmitted on queue 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-mac_local_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of local faults in L1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-mac_remote_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of remote faults in L1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_size_64_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received that are 64 bytes in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_size_65_to_127_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received that are between 65 and 127 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_size_128_to_255_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received that are between 128 and 255 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_size_256_to_511_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received that are between 256 and 511 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_size_512_to_1023_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received that are between 512 and 1023 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_size_1024_to_max_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets received that are between 1024 and 1522 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_broadcast_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of broacast packets the driver has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_multicast_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of multicast packets the port has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_fragment_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of fragmented packets the port has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_undersize_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of undersized packets the port has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_oversize_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of oversized packets the port has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_jabber_errors</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of jabber packets the port has received</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_size_64_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted that are 64 bytes in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_size_65_to_127_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted that are between 65 and 127 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_size_128_to_255_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted that are between 128 and 255 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_size_256_to_511_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted that are between 256 and 511 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_size_512_to_1023_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted that are between 512 and 1023 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_size_1024_to_max_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of packets transmitted that are between 1024 and 1522 bytes (inclusive) in length</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_multicast_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of multicast packets the port has transmitted</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_broadcast_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of broadcast packets the tx has transmitted</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority0_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority1_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority2_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority3_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 3</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority4_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 4</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority5_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 5</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority6_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 6</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority7_dropped</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of incoming packets the driver has dropped for priority 7</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority0_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority1_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority2_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority3_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 3</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority4_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 4</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority5_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 5</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority6_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 6</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority7_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has received for priority 7</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority0_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority1_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority2_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority3_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 3</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority4_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 4</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority5_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 5</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-rx_priority6_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 6</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-rx_priority7_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has received for priority 7</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority0_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority1_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority2_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority3_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 3</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority4_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 4</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority5_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 5</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority6_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 6</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority7_xon_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xon packets the port has transmitted for priority 7</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority0_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority1_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority2_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority3_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 3</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority4_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 4</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority5_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 5</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority6_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 6</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority7_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of xoff packets the port has transmitted for priority 7</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority0_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 0</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority1_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 1</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority2_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 2</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority3_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 3</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority4_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 4</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority5_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 5</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
dpdk_telemetry-tx_priority6_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 6</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
dpdk_telemetry-tx_priority7_xon_to_xoff_packets</p></td>
<td><p><br />
INT</p></td>
<td><p><br />
number of times a transition between xon to xoff has occurred for priority 7</p></td>
<td><p><br />
</p></td>
</tr>
</tbody>
</table>

## Example graph

*None yet. Add one now\!*

## Dependencies

  - libjansson

## History

The *DPDK telemetry* plugin has been available since version 5.11.

## See also

[DPDK Telemetry plugin tests](https://wiki.opnfv.org/display/fastpath/DPDK+telemetry+plugin+test+cases) [DPDK Telemetry plugin overview](https://wiki.opnfv.org/display/fastpath/DPDK+Telemetry+Plugin)
