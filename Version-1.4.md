## Changes

### Release 1.4

Released on *Saturday, July 09, 2005*.

  - [Traffic](Plugin-Interface "wikilink") is now collected for all interfaces that can be found
  - [Temperature-statistics](Plugin-Sensors "wikilink") are read from lm-sensors if available

### Release 1.4.1

Released on *Sunday, July 10, 2005*.

  - The traffic rrd-file is now created with [DS](Data-source "wikilink")-type `COUNTER` which I forgot to correct when I changed that module.

### Release 1.4.2

Released on *Monday, July 11, 2005*.

  - The [meminfo](Plugin-Memory "wikilink") module has been changed to work with more platforms and/or kernel versions.
