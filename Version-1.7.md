## Changes

### Release 1.7.0

Released on *Thursday, August 25, 2005*.

  - Support for [libstatgrab](libstatgrab "wikilink") for [load](load "wikilink"), [memory usage](Plugin-Memory "wikilink") and [network traffic](Plugin-Interface "wikilink"). [CPU](Plugin-CPU "wikilink")- and [disk](disk "wikilink")-usage are not (yet) supported, since libstatgrab returns insufficient information. I will contact the authors.
  - Improved the CPU-initialization code for Solaris. Apparently CPUs aren't necessarily counted linear which is now handled correctly.
