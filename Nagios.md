**Nagios** is a free, open source monitoring tool. *collectd* can interact with *Nagios* in a number of ways:

  - **[collectd-nagios](collectd-nagios "wikilink")**, a tool that can export *collectd* data in a *Nagios*-compatible format. See the [collectd-nagios(1)](http://collectd.org/documentation/manpages/collectd-nagios.1.shtml) manpage for details.
  - **[exec-nagios.px](Plugin-exec-nagios.px "wikilink")**, a script for the [Exec plugin](Plugin-Exec "wikilink") that can be used to execute *Nagios* checks and import “performance data”. See the inline documentation in [contrib/exec-nagios.px](https://github.com/collectd/collectd/blob/main/contrib/exec-nagios.px) for more information.
