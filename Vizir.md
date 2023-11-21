**Vizir** is a [Web-UI](List-of-front-ends "wikilink") to display all your monitoring graphs. It can handle data from different sources (only *Collectd* [RRD](Plugin-RRDtool "wikilink") files supported at the moment). The main goal of the project is to provide an unified view of all your monitoring data, coming from multiple software and installations.

It uses a ruby DSL to define dashboards, graphs and metrics. This allows to programmatically define the way you want to display your data.

The application is written in Ruby, using the Ruby on Rails 3 framework (currently in beta). The graphs rendering is done using the [Rickshaw](http://code.shutterstock.com/rickshaw/) Javascript library and [jQuery](http://jquery.com/).

## Dependencies

  - Ruby 1.9
  - bundler gem
  - librrd
