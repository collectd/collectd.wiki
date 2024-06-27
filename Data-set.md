The **data\_set\_t** structure describes a value being passed around in *collectd*. It serves a similar purpose as a *schema* in relational databases and describes the data contained in a [value-list-t](value-list-t "wikilink") structure. The **type** field in the *value list* is used to refer to one specific *data set*. The two terms, “data set” and “type”, are often used interchangeably in the documentation.

The following information is stored in this structure:

  - A *type* (a name), by which this struct is uniquely identified.
  - One of more [data-sources](data-source "wikilink"), where each data source contains:
      - The name of the data source. If there is only one data source, this name is usually “value”.
      - The type of the data source, i. e. one of [`DS_TYPE_COUNTER`](Data-source "wikilink"), [`DS_TYPE_GAUGE`](Data-source "wikilink"), [`DS_TYPE_DERIVE`](Data-source "wikilink"), and [`DS_TYPE_ABSOLUTE`](Data-source "wikilink").
      - A minimum and a maximum value, both of which may be *NaN* (not a number).

## Definition of the struct

The structure is defined in [src/daemon/plugin.h](https://github.com/collectd/collectd/blob/main/src/daemon/plugin.h) as follows:

``` c
 struct data_source_s
 {
   char   name[DATA_MAX_NAME_LEN];
   int    type;
   double min;
   double max;
 };
 typedef struct data_source_s data_source_t;

 struct data_set_s
 {
   char           type[DATA_MAX_NAME_LEN];
   int            ds_num;
   data_source_t *ds;
 };
 typedef struct data_set_s data_set_t;
```

## Definition of new types

Types are defined in a configuration file called *types.db*. See the [types.db(5)](http://collectd.org/documentation/manpages/types.db.5.shtml) manual page for details.

## Look-up

The data set can be queried from the daemon using the `plugin_get_ds` function declared in [src/daemon/plugin.h](https://github.com/collectd/collectd/blob/main/src/daemon/plugin.h). The *type* member of a [value-list-t](value-list-t "wikilink") can be used for this.
