The following is a **list of front-ends** to the data collected by *collectd*.

| Name                                                    | Type        | Framework                                           | Engine            | Flush     |
| ------------------------------------------------------- | ----------- | --------------------------------------------------- | ----------------- | --------- |
| [Collectd-Graph-Panel](Collectd-Graph-Panel "wikilink") | Web-based   | PHP                                                 | RRDtool           | Yes       |
| [Collectd-Graph-Z](Collectd-Graph-Z "wikilink")         | Web-based   | PHP (based on CGP)                                  | RRDtool           | Yes       |
| [Collectd-web](Collectd-web "wikilink")                 | Web-based   | CGI                                                 | RRDtool           | No        |
| [CollectGraph](CollectGraph "wikilink")                 | Web-based   | MoinMoin wiki                                       | *unknown*         | *unknown* |
| [Collection-3](Collection-3 "wikilink")                 | Web-based   | CGI                                                 | RRDtool           | Yes       |
| [Collection-4](Collection-4 "wikilink")                 | Web-based   | FastCGI                                             | gRaphaël, RRDtool | No        |
| [Collectd-carbon](Collectd-carbon "wikilink")           | Web-based   | Django                                              | Graphite/Carbon   | No        |
| [collectw](collectw "wikilink")                         | Web-based   | FastCGI                                             | gRaphaël          | No        |
| [EcoStats](EcoStats "wikilink")                         | Web-based   | CGI                                                 | RRDtool           | No        |
| [Facette](Facette "wikilink")                           | Web-based   | Go http package                                     | HighCharts        | Yes       |
| [Heymon](Heymon "wikilink")                             | Web-based   | Ruby on Rails                                       | RRDtool           | No        |
| [Jarmon](Jarmon "wikilink")                             | Web-based   | jQuery, Javascript RRD, Flowplayer Tools, (Twisted) | Flot              | No        |
| [kcollectd](kcollectd "wikilink")                       | Stand-alone | KDE                                                 | Qt                | No        |
| [Observium](Observium "wikilink")                       | Web-based   | PHP                                                 | RRDtool           | Yes       |
| [PerfWatcher](PerfWatcher "wikilink")                   | Web-based   | PHP                                                 | RRDtool           | Yes       |
| [Visage](Visage "wikilink")                             | Web-based   | Ruby + Sinatra, MooTools                            | HighCharts (SVG)  | No        |
| [Vizir](Vizir "wikilink")                               | Web-based   | Ruby on Rails                                       | Rickshaw/D3js     | Yes       |
| [Sick Muse](Sick-Muse "wikilink")                       | Web-based   | Python, jQuery, Backbone.js                         | Flot              | unknown   |
| [RRDscout](RRDscout "wikilink")                         | Web-based   | Python2.6, Flask                                    | RRDtool           | unknown   |
| [rrd2html.rb](rrd2html.rb "wikilink")                   | CGI script  | Ruby                                                | RRDtool          | no
| [CollectRack](https://github.com/LevitatingBusinessMan/collectrack/)                   | Web-based  | Ruby                                                | RRDtool          | Yes
## Legend

  - Type
    Type of front-end. Currently the categories are *Web-based* and *Stand-alone*.
  - Framework
    Execution framework used.
  - Engine
    Program or library used for drawing graphs from the available data.
  - Flush
    Whether or not the front-end is able to send a [FLUSH](Plain-text-protocol "wikilink") command to the daemon before querying the data for the graph. This is interesting when the *CacheTimeout* option of the [RRDtool plugin](Plugin-RRDtool "wikilink") has been set to a high value.
