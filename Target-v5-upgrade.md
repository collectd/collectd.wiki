| **Name:**         | v5 upgrade target                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| **Type:**         | target                                                                                                 |
| **Status:**       | supported                                                                                              |
| **FirstVersion:** | [5.0](Version-5.0 "wikilink")                                                                          |
| **Copyright:**    | *2008–2010* Florian octo Forster                                                                       |
| **License:**      | LGPLv2.1                                                                                               |
| **Manpage:**      | [collectd.conf(5)](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#available_targets) |
| See also:         | [List of Targets](Table-of-Targets "wikilink")                                                         |

The **v5 upgrade target** can be used to upgrade *version 4* data to a changed *version 5* layout. For example, it ensures that the interface name is assigned to the *[plugin instance](Naming-schema "wikilink")* rather than the *type instance* and converts the *df* [type](type "wikilink") to the *df\_complex* type.

## Synopsis

```
 LoadPlugin target_v5upgrade
 <Chain "PreCache">
    Target "v5upgrade"
 </Chain>
```

## Implemented upgrades

### Df type

Convert the *df* type to the *df\_complex* type:

  -
    {|

| rowspan="2" | df | rowspan="2" | → | df\_complex-used |- | df\_complex-free |}

`  !!! ATTENTION !!!`
`  Please note, what `*`df`*` type is used not only by `*`df`*` plugin, but in other plugins too.`
`  `*`Memcached`*` plugin still uses `*`df`*` type in new versions, not `*`df_complex`*`, `
`but `*`v5upgrade`*` converts types without checking plugin. `
`  So, while using `*`v5upgrade`*` target you will get memcached data stored`
`into `*`df_complex`*` type RRDs, and after finishing migration and disabling`
*`v5upgrade`*` target you will get this data stored as `*`df`*` type again. `
`  Please note this, and check for this at other plugins too.`

### [Interface plugin](Plugin-Interface "wikilink")

Ensure the interface name is assigned to the *plugin instance*, not the *type instance*.

### Mysql\_qcache type

Convert the *mysql\_qcache* type to the *cache\_result* and *cache\_size* types:

  -
    {|

| rowspan="5" | mysql\_qcache | rowspan="5" | → | cache\_result-qcache-hits |- | cache\_result-qcache-inserts |- | cache\_result-qcache-not\_cached |- | cache\_result-qcache-prunes |- | cache\_size-qcache |}

### Mysql\_threads type

Convert the *mysql\_threads* type to the *threads* and *total\_threads* types:

  -
    {|

| rowspan="4" | mysql\_threads | rowspan="4" | → | threads-running |- | threads-connected |- | threads-cached |- | total\_threads-created |}

### Arc\_counts type

Convert the *arc\_counts* type to the *cache\_result* type:

  -
    {|

| rowspan="4" | arc\_counts-*(hits/misses)* | rowspan="4" | → | cache\_result-demand\_data-*(hit/miss)* |- | cache\_result-demand\_metadata-*(hit/miss)* |- | cache\_result-prefetch\_data-*(hit/miss)* |- | cache\_result-prefetch\_metadata-*(hit/miss)* |}

### Arc\_l2\_bytes type

Convert the *arc\_l2\_bytes* type to the *io\_octets* type:

  -
    arc\_l2\_bytes → io\_octets-L2

### Arc\_l2\_size type

Convert the *arc\_l2\_size* type to the *cache\_size* type:

  -
    arc\_l2\_size → cache\_size-L2

### Arc\_ratio type

Convert the *arc\_ratio* type to the *cache\_ratio* type. Adapt the *type instance* “L1” to “arc”.

  -
    arc\_ratio-L1 → cache\_ratio-arc
    arc\_ratio-L2 → cache\_ratio-L2

### Arc\_size type

Convert the *arc\_size* type to the *cache\_size* type. Only the [data-source](data-source "wikilink") “current” is converted, the other three data sources represent static configuration settings and will be omitted.

  -
    arc\_size *(current)* → cache\_size-arc

## Dependencies

  - *none*
