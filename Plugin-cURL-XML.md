| **Name:**         | cURL-XML plugin                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Type:**         | read                                                                                                 |
| **Callbacks:**    | config, read                                                                                         |
| **Status:**       | supported                                                                                            |
| **FirstVersion:** | [4.10](Version-4.10 "wikilink")                                                                      |
| **Copyright:**    | *2009,2010* Amit Gupta                                                                               |
| **License:**      | GPLv2                                                                                                |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_curl_xml) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                       |

The **cURL-XML plugin** reads files using *libcurl* and parses it as *Extensible Markup Language* (XML). The parsed tree is then traversed according to the user's configuration, using the *[XML Path Language](http://www.w3schools.com/Xpath/)* (XPath).

This plugin is a *generic plugin*, i.e. it cannot work without configuration, because there is no reasonable default behavior. Please read [the *Plugin curl\_xml* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_curl_xml) of the *collectd.conf(5)* manual page for an in-depth description of the plugin's configuration.

## Synopsis

  -
    *→ See: [Plugin-cURL-XML/Config](Plugin-cURL-XML/Config "wikilink")*

<!-- end list -->

```
 <Plugin "curl_xml">
   <URL "<nowiki>http://localhost/stats.xml</nowiki>">
     Host "my_host"
     Instance "some_instance"
     User "collectd"
     Password "thaiNg0I"
     VerifyPeer true
     VerifyHost true
     CACert "/path/to/ca.crt"

     <xpath "table[@id=\"magic_level\"]/tr">
       Type "magic_level"
       #InstancePrefix "prefix-"
       InstanceFrom "td[1]"
       ValuesFrom "td[2]/span[@class=\"level\"]"
     </xpath>
   </URL>
 </Plugin>
```

## Example graphs

*None yet. Add one now\!*

## Dependencies

  - [libcurl](http://curl.haxx.se/)
  - [libxml2](http://xmlsoft.org/)

## See also

  - [Example configurations](Plugin-cURL-XML/Config "wikilink")
  - [cURL plugin](Plugin-cURL "wikilink")
  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink")
