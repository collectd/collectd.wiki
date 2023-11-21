| **Name:**         | RegEx match                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| **Type:**         | match                                                                                                  |
| **Status:**       | supported                                                                                              |
| **FirstVersion:** | [4.6](Version-4.6 "wikilink")                                                                          |
| **Copyright:**    | *2008* Florian octo Forster                                                                            |
| **License:**      | GPLv2                                                                                                  |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#available_matches) |
| See also:         | [List of Matches](Table-of-Matches "wikilink")                                                         |

## Description

The **Value match** matches *value lists* by the actual values they contain, using minimum and maximum thresholds. If the [value-list](value-list "wikilink") contains multiple values ([data-sources](data-source "wikilink")), you can select whether *all* or *any* data sources need to match for a successful match. This match is usually used in conjunction with the [RegEx match](Match-RegEx "wikilink").

This match only works with the values converted to a rate. If you match network traffic, for example, which is usually provided as a counter value, this match will not work with the actual (integer) counter value, but with the *rate*, the change over time. (Academics like to call this the *time differential*.) The conversion is done using the global [value cache](Global-cache "wikilink"). (Academics: *Finite difference*. ;) Using this match in the *PreCache* chain therefore only works reliably for *gauge* values\! See [Chains\#Pre--and-post-cache-chains](Chains#Pre--and-post-cache-chains "wikilink") for details.

## Synopsis

```
 <Match "value">
   Min   0
   Max 100
   Invert true
   Satisfy "Any"
 </Match>
```

Match if the value of any data source is outside the range of 0–100.

## Dependencies

  - *none*

## History

The *Value* match has been available since version 4.6.0.
