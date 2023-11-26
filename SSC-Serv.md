![Screenshot of the *SSC Serv* configuration panel.](SSC-Config-General.png "Screenshot of the SSC Serv configuration panel.") **SSC Serv** is a service for Microsoft<sup>®</sup> Windows, which collects system statistics and submits them to a central statistics server. It is similar to and compatible with *collectd*. *SSC Serv* is intended to be an outpost of *collectd* in the Windows world and isn't really useful without a *collectd* server instance.

*SSC Serv* was written by [Florian Forster](https://github.com/octo/) in order to allow *collectd* to be a solution in heterogeneous networks including Windows servers.

## Available plugins

![Graph of the *memory plugin*.](SSC-Memory-Plugin.png "Graph of the memory plugin.") *SSC Serv* is broken up into *plugins*, [just like *collectd*](Table-of-Plugins "wikilink"). Currently (version 2.0.0), the following plugins are included:

  - cpu
  - df
  - disk
  - interface
  - memory
  - network
  - terminal\_services

## See also

  - [SSC Serv website](http://ssc-serv.com/)
  - [Download](http://ssc-serv.com/download.shtml) (free trial version)
