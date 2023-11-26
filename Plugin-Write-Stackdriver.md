| **Name:**         | Write Stackdriver plugin                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| **Type:**         | write                                                                                                         |
| **Callbacks:**    | config, flush, init, write                                                                                    |
| **Status:**       | in development                                                                                                |
| **FirstVersion:** | [5.9](Version-5.9 "wikilink")                                                                                 |
| **Copyright:**    | *2018* [Florian Forster](https://github.com/octo/)                                                            |
| **License:**      | MIT License                                                                                                   |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_write_stackdriver) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                                |

The **Write Stackdriver plugin** stores metrics in *Google Stackdriver*.

## Synopsis

```
 LoadPlugin "write_stackdriver"
 <Plugin "write_stackdriver">
   CredentialFile "/path/to/gcp-project-id-12345.json"
 </Plugin>
```

## Dependencies

  - libyajl, version 2
  - libcurl
  - OpenSSL

## See also

  - <https://cloud.google.com/stackdriver/>
