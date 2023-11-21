The **JavaScript Object Notation** **(JSON)** is a data interchange format with a simple and straight forward grammar.

A sample [`value-list-t`](value-list-t "wikilink") converted to *JSON* would look like this:

``` javascript
 [
   {
     "values":  [1901474177],
     "dstypes":  ["counter"],
     "dsnames":    ["value"],
     "time":      1280959128,
     "interval":          10,
     "host":            "leeloo.octo.it",
     "plugin":          "cpu",
     "plugin_instance": "0",
     "type":            "cpu",
     "type_instance":   "idle"
   }
 ]
```

You can use the header [src/utils\_format\_json.h](https://github.com/collectd/collectd/blob/main/src/utils_format_json.h) for an interface to conversion functions.

## See also

  - [cURL-JSON plugin](Plugin-cURL-JSON "wikilink")
  - [AMQP plugin](Plugin-AMQP "wikilink")
  - [Write HTTP plugin](Plugin-Write-HTTP "wikilink")
  - <http://www.json.org/>
