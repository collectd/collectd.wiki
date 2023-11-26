[List-of-versions](List-of-versions "wikilink")

  - [Version-3.11](Version-3.11 "wikilink")
  - [Version-3.10](Version-3.10 "wikilink")
  - [Version-3.9](Version-3.9 "wikilink")
  - [Version-3.8](Version-3.8 "wikilink")
  - [Version-3.7](Version-3.7 "wikilink")
  - [Version-3.6](Version-3.6 "wikilink")
  - [Version-3.5](Version-3.5 "wikilink")
  - [Version-3.4](Version-3.4 "wikilink")
  - [Version-3.3](Version-3.3 "wikilink")
  - [Version-3.2](Version-3.2 "wikilink")
  - [Version-3.1](Version-3.1 "wikilink")
  - [Version-3.0](Version-3.0 "wikilink")

## Changes

### Release 3.11.0

Released on *Friday, December 22, 2006*.

  - *collectd:* The new command line option \`-P' makes it easier for distributors to change the location of PID-files.
  - *collectd:* The daemon shuts down faster now which makes it easier to write init.d-scripts for it.
  - [Apache plugin](Plugin-Apache "wikilink"): Increase the buffersize to 16k, because the 4k buffer caused problems every now and then.
  - [DF plugin](Plugin-DF "wikilink"): New config options allow to ignore certain mountpoints, filesystem types or devices.
  - [DNS plugin](Plugin-DNS "wikilink"): The new dns plugin uses `libpcap` to capture DNS traffic and interprets it. It collects traffic as well as qtype, opcode and rcode counts.
  - [E-Mail plugin](Plugin-E-Mail "wikilink"): *Sebastian Harl* has contributed this plugin which counts received mails in categories (e.g. ham, spam, virus), spam score (as given by [SpamAssassin](http://spamassassin.apache.org/)) and check types.
  - [MBMon plugin](Plugin-MBMon "wikilink"): *Flavio Stanchina* has contributed this plugin which uses `mbmon` to gather information from sensors on the motherboard.
  - [Processes plugin](Plugin-Processes "wikilink"): Collect detailed statistics for configured processes, that's process and thread count, CPU usage, resident segment size and pagefaults.
  - [Multimeter plugin](Plugin-Multimeter "wikilink"): *Peter Holik* contributed a new plugin which queries multimeters.
  - [Sensors plugin](Plugin-Sensors "wikilink"): *Lubos Stanek* has put much effort into improving this plugin, including *extended naming*, collection of voltage values and the possibility to ignore certain values.

### Release 3.11.1

Released on *Saturday, February 10, 2007*.

  - [DF plugin](Plugin-DF "wikilink"): Some wrong defines have been fixed so the plugin works under Solaris again.
  - [DNS plugin](Plugin-DNS "wikilink"): The usage of a struct has been fixed to work with non-GNU libcs.
  - [Processes plugin](Plugin-Processes "wikilink"): Some missing defines have been added so the plugin compiles cleanly under FreeBSD and presumably other UNIXes.

### Release 3.11.2

Released on *Sunday, February 11, 2007*.

  - *plugin:* Catch NULL-pointer and try to fix them. Otherwise the NULL-pointer may have been passed to `printf` which causes a segfault with some libcs.

### Release 3.11.3

Released on *Friday, March 30, 2007*.

  - *configure:* Have the configure-script define \`HAVE\_LIBKSTAT' instead of the unused \`COLLECT\_KSTAT'.

### Release 3.11.4

Released on *Tuesday, April 10, 2007*.

  - [DNS plugin](Plugin-DNS "wikilink"): Change the order of includes to make the plugin compile under FreeBSD.

### Release 3.11.5

Released on *Tuesday, May 29, 2007*.

  - *configure:* Added \`AC\_SYS\_LARGEFILE' for LFS.
  - [NTPd plugin](Plugin-NTPd "wikilink"): Fix a potential buffer overflow.
  - [Processes plugin](Plugin-Processes "wikilink"): Fix a bug when run under Linux 2.4. All processes were accounted as `zombies`.

### Release 3.11.6

Released on *Friday, August 31, 2007*.

  - [Processes plugin](Plugin-Processes "wikilink"): Fix a potential segmentation fault.

### Release 3.11.7

Released on *Friday, September 28, 2007*.

  - [Wireless plugin](Plugin-Wireless "wikilink"): Correct the handling of cards returning signal and noise quality as percentage.
