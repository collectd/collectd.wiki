**Graphs on Rails** is a [Web-UI](List-of-front-ends "wikilink") to display all your monitoring graphs. It can handle data from different sources (named *Data Providers*). The main goal of the project is to provide an unified view of all your monitoring data, coming from multiple software and installations.

The first and only (at the moment) Data Provider uses *Collectd* [RRD](Plugin-RRDtool "wikilink") files.

The application is written in Ruby, using the Ruby on Rails 3 framework (currently in beta). The graphs rendering is done using the [Flot](http://code.google.com/p/flot/) Javascript library and [jQuery](http://jquery.com/).

## Dependencies

  - Ruby 1.8.7 or 1.9.2-head
  - bundler gem
