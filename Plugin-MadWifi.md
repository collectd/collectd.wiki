| **Name:**         | MadWifi plugin                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                |
| **Callbacks:**    | config, read                                                                                        |
| **Status:**       | supported                                                                                           |
| **FirstVersion:** | [4.8](Version-4.8 "wikilink")                                                                       |
| **Copyright:**    | *2009* Ondrej Zajicek                                                                               |
| **License:**      | GPLv2                                                                                               |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_madwifi) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                      |

The **MadWifi plugin** collects information about Atheros wireless LAN chipsets from the *MadWifi* driver. It uses the `/sys` filesystem to identify cards handled by this driver automatically but can be configured manually, too. Because *very many* statistics are available, an advanced selection mechanism is provided.

## Synopsis

```
 <Plugin "madwifi">
   Interface "wlan0"
   Source "SysFS"
   WatchSet "None"
   WatchAdd "node_octets"
   WatchAdd "node_rssi"
   WatchAdd "is_rx_acl"
   WatchAdd "is_scan_active"
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Available statistics

### Special statistics

| Name           | Description                                                          | Default |
| -------------- | -------------------------------------------------------------------- | ------- |
| node\_octets   | RX and TX data count <small>(per node)</small>                       | enabled |
| node\_rssi     | Received signal strength indication (RSSI) <small>(per node)</small> | enabled |
| node\_tx\_rate | used TX rate <small>(per node)</small>                               | enabled |
| ath\_nodes     | the number of associated nodes <small>(per interface)</small>        | enabled |

### Node statistics

All the following statistics are collected *per node*, i. e. there will be one file for each node associated with the interface. If the interface acts as an *Access Point* (AP), there is one node per one associated station. If the interface acts as an *Station* (sta), there is an node representing AP with which the station is associated.

| Name                 | Description                   | Default    |
| -------------------- | ----------------------------- | ---------- |
| ns\_rx\_data         | RX data frames                | enabled    |
| ns\_rx\_mgmt         | RX management frames          | enabled    |
| ns\_rx\_ctrl         | RX control frames             | enabled    |
| ns\_rx\_ucast        | RX unicast frames             | disabled   |
| ns\_rx\_mcast        | RX multi/broadcast frames     | disabled   |
| ns\_rx\_beacons      | RX beacon frames              | disabled   |
| ns\_rx\_proberesp    | RX probe response frames      | disabled   |
| ns\_rx\_dup          | RX discard because it's a dup | enabled    |
| ns\_rx\_noprivacy    | RX with WEP but privacy off   | summarized |
| ns\_rx\_wepfail      | RX WEP processing failed      | summarized |
| ns\_rx\_demicfail    | RX demic failed               | summarized |
| ns\_rx\_decap        | RX decapsulation failed       | summarized |
| ns\_rx\_defrag       | RX defragmentation failed     | summarized |
| ns\_rx\_disassoc     | RX disassociation             | disabled   |
| ns\_rx\_deauth       | RX deauthentication           | disabled   |
| ns\_rx\_decryptcrc   | RX decrypt failed on CRC      | summarized |
| ns\_rx\_unauth       | RX on unauthorized port       | summarized |
| ns\_rx\_unencrypted  | RX unecrypted with privacy    | summarized |
| ns\_tx\_data         | TX data frames                | enabled    |
| ns\_tx\_mgmt         | TX management frames          | enabled    |
| ns\_tx\_ucast        | TX unicast frames             | disabled   |
| ns\_tx\_mcast        | TX multi/broadcast frames     | disabled   |
| ns\_tx\_probereq     | TX probe request frames       | disabled   |
| ns\_tx\_uapsd        | TX on uapsd queue             | disabled   |
| ns\_tx\_novlantag    | TX discard due to no tag      | summarized |
| ns\_tx\_vlanmismatch | TX discard due to of bad tag  | summarized |
| ns\_tx\_eosplost     | uapsd EOSP retried out        | disabled   |
| ns\_ps\_discard      | ps discard due to of age      | disabled   |
| ns\_uapsd\_triggers  | uapsd triggers                | disabled   |
| ns\_tx\_assoc        | \[re\]associations            | enabled    |
| ns\_tx\_auth         | \[re\]authentications         | enabled    |
| ns\_tx\_deauth       | deauthentications             | disabled   |
| ns\_tx\_disassoc     | disassociations               | disabled   |
| ns\_psq\_drops       | power save queue drops        | disabled   |

### Interface statistics

The following statistics are collected *per interface*.

| Name                          | Description                                      | Default    |
| ----------------------------- | ------------------------------------------------ | ---------- |
| is\_rx\_badversion            | RX frame with bad version                        | summarized |
| is\_rx\_tooshort              | RX frame too short                               | summarized |
| is\_rx\_wrongbss              | RX from wrong BSSID                              | enabled    |
| is\_rx\_dup                   | RX discard due to it's a duplication             | enabled    |
| is\_rx\_wrongdir              | RX with wrong direction                          | summarized |
| is\_rx\_mcastecho             | RX discard due to multicast echo                 | disabled   |
| is\_rx\_notassoc              | RX discard due to not associated to a station    | summarized |
| is\_rx\_noprivacy             | RX with WEP but privacy off                      | summarized |
| is\_rx\_unencrypted           | RX without WEP and privacy on                    | summarized |
| is\_rx\_wepfail               | RX WEP processing failed                         | summarized |
| is\_rx\_decap                 | RX decapsulation failed                          | summarized |
| is\_rx\_mgtdiscard            | RX discard management frames                     | disabled   |
| is\_rx\_ctl                   | RX discard control frames                        | disabled   |
| is\_rx\_beacon                | RX beacon frames                                 | disabled   |
| is\_rx\_rstoobig              | RX rate set truncated                            | disabled   |
| is\_rx\_elem\_missing         | RX required element missing                      | summarized |
| is\_rx\_elem\_toobig          | RX element too big                               | summarized |
| is\_rx\_elem\_toosmall        | RX element too small                             | summarized |
| is\_rx\_elem\_unknown         | RX element unknown                               | enabled    |
| is\_rx\_badchan               | RX frame with invalid channel                    | summarized |
| is\_rx\_chanmismatch          | RX frame channel mismatch                        | summarized |
| is\_rx\_nodealloc             | RX frame dropped                                 | summarized |
| is\_rx\_ssidmismatch          | RX frame SSID mismatch                           | enabled    |
| is\_rx\_auth\_unsupported     | RX with unsupported authentication algorithm     | summarized |
| is\_rx\_auth\_fail            | RX station authentication failure                | summarized |
| is\_rx\_auth\_countermeasures | RX authentication discard due to countermeasures | summarized |
| is\_rx\_assoc\_bss            | RX assoc from wrong BSSID                        | summarized |
| is\_rx\_assoc\_notauth        | RX assoc without authentication                  | summarized |
| is\_rx\_assoc\_capmismatch    | RX assoc with cap mismatch                       | summarized |
| is\_rx\_assoc\_norate         | RX assoc with no rate match                      | summarized |
| is\_rx\_assoc\_badwpaie       | RX assoc with bad WPA IE                         | summarized |
| is\_rx\_deauth                | RX deauthentication                              | enabled    |
| is\_rx\_disassoc              | RX disassociation                                | enabled    |
| is\_rx\_badsubtype            | RX frame with unknown subtype                    | summarized |
| is\_rx\_nobuf                 | RX failed for lack of buffers                    | summarized |
| is\_rx\_decryptcrc            | RX decrypt failed on CRC                         | summarized |
| is\_rx\_ahdemo\_mgt           | RX discard ahdemo management frame               | disabled   |
| is\_rx\_bad\_auth             | RX bad authentication request                    | summarized |
| is\_rx\_unauth                | RX on unauthorized port                          | summarized |
| is\_rx\_badkeyid              | RX with incorrect key ID                         | summarized |
| is\_rx\_ccmpreplay            | RX sequence number violation (CCMP),             | disabled   |
| is\_rx\_ccmpformat            | RX format bad (CCMP),                            | disabled   |
| is\_rx\_ccmpmic               | RX MIC check failed (CCMP),                      | disabled   |
| is\_rx\_tkipreplay            | RX sequence number violation (TKIP),             | disabled   |
| is\_rx\_tkipformat            | RX format bad (TKIP),                            | disabled   |
| is\_rx\_tkipmic               | RX MIC check failed (TKIP),                      | disabled   |
| is\_rx\_tkipicv               | RX ICV check failed (TKIP),                      | disabled   |
| is\_rx\_badcipher             | RX failed due to of key type                     | disabled   |
| is\_rx\_nocipherctx           | RX failed due to missing key setup               | disabled   |
| is\_rx\_acl                   | RX discard due to of ACL policy                  | disabled   |
| is\_rx\_ffcnt                 | RX fast frames                                   | disabled   |
| is\_rx\_badathtnl             | driver key allocation failed                     | summarized |
| is\_tx\_nobuf                 | TX failed for lack of buffers                    | summarized |
| is\_tx\_nonode                | TX failed for no node                            | summarized |
| is\_tx\_unknownmgt            | TX of unknown management frame                   | summarized |
| is\_tx\_badcipher             | TX failed due to of key type                     | summarized |
| is\_tx\_nodefkey              | TX failed due to no default key                  | summarized |
| is\_tx\_noheadroom            | TX failed due to no space                        | summarized |
| is\_tx\_ffokcnt               | TX fast frames sent success                      | disabled   |
| is\_tx\_fferrcnt              | TX fast frames sent success                      | disabled   |
| is\_scan\_active              | active scans started                             | disabled   |
| is\_scan\_passive             | passive scans started                            | disabled   |
| is\_node\_timeout             | nodes timed out inactivity                       | disabled   |
| is\_crypto\_nomem             | no memory for crypto context                     | disabled   |
| is\_crypto\_tkip              | TKIP crypto done in software                     | disabled   |
| is\_crypto\_tkipenmic         | TKIP en-MIC done in software                     | disabled   |
| is\_crypto\_tkipdemic         | TKIP de-MIC done in software                     | disabled   |
| is\_crypto\_tkipcm            | TKIP counter measures                            | disabled   |
| is\_crypto\_ccmp              | CCMP crypto done in software                     | disabled   |
| is\_crypto\_wep               | WEP crypto done in software                      | disabled   |
| is\_crypto\_setkey\_cipher    | cipher rejected key                              | disabled   |
| is\_crypto\_setkey\_nokey     | no key index for setkey                          | disabled   |
| is\_crypto\_delkey            | driver key delete failed                         | disabled   |
| is\_crypto\_badcipher         | unknown cipher                                   | disabled   |
| is\_crypto\_nocipher          | cipher not available                             | disabled   |
| is\_crypto\_attachfail        | cipher attach failed                             | disabled   |
| is\_crypto\_swfallback        | cipher fallback to software                      | disabled   |
| is\_crypto\_keyfail           | driver key allocation failed                     | disabled   |
| is\_crypto\_enmicfail         | en-MIC failed                                    | disabled   |
| is\_ibss\_capmismatch         | merge failed-cap mismatch                        | summarized |
| is\_ibss\_norate              | merge failed-rate mismatch                       | summarized |
| is\_ps\_unassoc               | ps-poll for unassociated station                 | disabled   |
| is\_ps\_badaid                | ps-poll with incorrect aid                       | disabled   |
| is\_ps\_qempty                | ps-poll with nothing to send                     | disabled   |

### Atheros statistics

The following statistics are available per physical *(master)* interface, usually called *wmaster0*.

| Name                | Description                                                       | Default    |
| ------------------- | ----------------------------------------------------------------- | ---------- |
| ast\_watchdog       | device reset by watchdog                                          | disabled   |
| ast\_hardware       | fatal hardware error interrupts                                   | disabled   |
| ast\_bmiss          | beacon miss interrupts                                            | disabled   |
| ast\_rxorn          | RX overrun interrupts                                             | disabled   |
| ast\_rxeol          | RX eol interrupts                                                 | disabled   |
| ast\_txurn          | TX underrun interrupts                                            | disabled   |
| ast\_mib            | mib interrupts                                                    | disabled   |
| ast\_tx\_packets    | packet sent on the interface                                      | disabled   |
| ast\_tx\_mgmt       | management frames transmitted                                     | disabled   |
| ast\_tx\_discard    | frames discarded prior to assoc                                   | enabled    |
| ast\_tx\_invalid    | frames discarded due to is device gone                            | summarized |
| ast\_tx\_qstop      | TX queue stopped because it's full                                | summarized |
| ast\_tx\_encap      | TX encapsulation failed                                           | summarized |
| ast\_tx\_nonode     | TX failed due to of no node                                       | summarized |
| ast\_tx\_nobuf      | TX failed due to of no TX buffer (data)                           | summarized |
| ast\_tx\_nobufmgt   | TX failed due to of no TX buffer (management)                     | summarized |
| ast\_tx\_xretries   | TX failed due to of too many retries                              | enabled    |
| ast\_tx\_fifoerr    | TX failed due to of FIFO underrun                                 | summarized |
| ast\_tx\_filtered   | TX failed due to transmit filtered                                | summarized |
| ast\_tx\_shortretry | TX on-chip retries (short)                                        | enabled    |
| ast\_tx\_longretry  | TX on-chip retries (long)                                         | enabled    |
| ast\_tx\_badrate    | TX failed due to of bogus transmit rate                           | summarized |
| ast\_tx\_noack      | TX frames with no ACK marked                                      | disabled   |
| ast\_tx\_rts        | TX frames with rts enabled                                        | disabled   |
| ast\_tx\_cts        | TX frames with cts enabled                                        | disabled   |
| ast\_tx\_shortpre   | TX frames with short preamble                                     | disabled   |
| ast\_tx\_altrate    | TX frames with alternate rate                                     | enabled    |
| ast\_tx\_protect    | TX frames with protection                                         | disabled   |
| ast\_rx\_orn        | RX failed due to of desc overrun                                  | summarized |
| ast\_rx\_crcerr     | RX failed due to bad CRC                                          | enabled    |
| ast\_rx\_fifoerr    | RX failed due to FIFO overrun                                     | summarized |
| ast\_rx\_badcrypt   | RX decryption failed                                              | summarized |
| ast\_rx\_badmic     | RX failed due to of MIC failure                                   | summarized |
| ast\_rx\_phyerr     | RX PHY error summary count                                        | enabled    |
| ast\_rx\_tooshort   | RX discarded due to frame too short                               | summarized |
| ast\_rx\_toobig     | RX discarded due to frame too large                               | summarized |
| ast\_rx\_nobuf      | RX setup failed due to of no skbuff                               | summarized |
| ast\_rx\_packets    | packet recv on the interface                                      | disabled   |
| ast\_rx\_mgt        | management frames received                                        | disabled   |
| ast\_rx\_ctl        | control frames received                                           | disabled   |
| ast\_be\_xmit       | beacons transmitted                                               | disabled   |
| ast\_be\_nobuf      | no skbuff available for beacon                                    | summarized |
| ast\_per\_cal       | periodic calibration calls                                        | disabled   |
| ast\_per\_calfail   | periodic calibration failed                                       | disabled   |
| ast\_per\_rfgain    | periodic calibration rfgain reset                                 | disabled   |
| ast\_rate\_calls    | rate control checks                                               | disabled   |
| ast\_rate\_raise    | rate control raised transmit rate                                 | disabled   |
| ast\_rate\_drop     | rate control dropped transmit rate                                | disabled   |
| ast\_ant\_defswitch | RX/default antenna switches                                       | disabled   |
| ast\_ant\_txswitch  | TX antenna switches                                               | disabled   |
| ast\_ant\_rx        | RX frames per antenna <small>(several values per antenna)</small> | enabled    |
| ast\_ant\_tx        | TX frames per antenna <small>(several values per antenna)</small> | enabled    |
|                     |                                                                   |            |

## Dependencies

  - Linux
      - `/sys` filesystem
      - *MadWifi* driver

## See also

  - <http://madwifi-project.org/>
  - [Wireless plugin](Plugin-Wireless "wikilink")
