## Description

This page described the plain text protocol used by some plugins to provide communication channels to the outside world. Using this protocol it is possible to submit statistics and notifications to the daemon as well as query the current value of collected statistics. Plugins currently using this protocol are [Exec](Plugin-Exec "wikilink") (partially) and [UnixSock](Plugin-UnixSock "wikilink"). A client-side implementation of this protocol is available as the *collectdclient* library starting with [version-4.6](version-4.6 "wikilink").

## Replies

Let's start with the replies, because they are simple and generic: Upon each request, the server answers with a one-line *status message* and possibly additional lines. The *status message* consists of a numeric status code, a space and a informative message.

For example:

`42 Answer to Life, the Universe, and Everything.`

The status code is less than zero to signal failure and greater than or equal to zero to signal success. If the value is greater than or equal to zero, it indicates the number of lines that are following the initial *status message*.

For example:

```
 3 Success
 foo
 bar
 baz
```

Note that these status messages are never actually passed to the *Exec* plugin. If you write a script or program to be used with the *Exec* plugin, you don't have to worry about return values at all.

## Requests

Now that we know how the daemon will answer, let's see what we can ask it.

Please note, what full request message must be limited to 1024 bytes, otherwise request will fail and you get message "Parsing options failed".

### GETVAL

#### Synopsis

<strong>`GETVAL`</strong>` `*`Identifier`*

#### Description

If the value identified by *[Identifier](Naming-schema "wikilink")* is found the complete *value-list* is returned. If the *Identifier* contains any spaces, it *must* be enclosed in double quotes. The response is a list of name-value-pairs, each pair on its own line (the number of lines is indicated by the status line — see above). Each name-value-pair is of the form `name=value`. Counter-values are converted to a rate, e. g. bytes per second. Undefined values are returned as "NaN".

#### Example

```
 <span style="color: silver;">-&gt; |</span> <span style="color: maroon;">GETVAL &quot;myhost/cpu-0/cpu-user&quot;</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">1 Value found</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">value=1.260000e+00</span>
```

#### Implemented by

  - [UnixSock](Plugin-UnixSock "wikilink") plugin

-----

### LISTVAL

#### Synopsis

<strong>`LISTVAL`</strong>

#### Description

Returns a list of the values available in the value cache together with the time of their last update, so that querying applications can issue a `GETVAL` command for the values that have changed. Each return value consists of the update time as an epoch value and the identifier, separated by a space. The update time is the time of the last value, as provided by the collecting instance and may be very different from the time the server considers to be "now".

#### Example

```
 <span style="color: silver;">-&gt; |</span> <span style="color: maroon;">LISTVAL</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">69 Values found</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">1182204284 myhost/cpu-0/cpu-idle</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">1182204284 myhost/cpu-0/cpu-nice</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">1182204284 myhost/cpu-0/cpu-system</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">1182204284 myhost/cpu-0/cpu-user</span>
      ...
```

#### Implemented by

  - [UnixSock](Plugin-UnixSock "wikilink") plugin

-----

### PUTVAL

#### Synopsis

<strong>`PUTVAL`</strong>` `*`Identifier`*` [`*`OptionList`*`] `*`Valuelist`*

#### Description

Submits one or more values (identified by *Identifier*) to the daemon which will dispatch it to all its write plugins.

The *OptionList* is an optional list of *Options*, where each option is a key-value-pair. A list of currently understood options can be found below, all other options will be ignored. Values that contain spaces must be quoted with double quotes.

*Valuelist* is a colon-separated list of the time and the values, each either an *unsigned integer* if the [data-source](data-source "wikilink") is of type *COUNTER* or *ABSOLUTE*<sup>(\*)</sup>, a *signed integer* if the data source is of type *DERIVE*<sup>(\*)</sup> or a *double* if the data source is of type *GAUGE*. You can submit an undefined *GAUGE* value by using “U”. When submitting “U” to a *COUNTER* the behavior is undefined. The time is given as epoch (i. e. standard UNIX time). You can use “N” instead of a time in epoch which is interpreted as “now”.

You can mix options and values, but the order is important: Options only effect following values, so specifying an option as last field is allowed, but useless. Also, an option applies to *all* following values, so you don’t need to re-set an option over and over again.

<small>**(\*)** The *ABSOLUTE* and *DERIVE* data source types have been added in *[Version-4.8](Version-4.8 "wikilink")*.</small>

#### Options

The currently defined *Options* are:

  - <strong>`interval`</strong>`=`*`seconds`*
    Gives the [interval](interval "wikilink") in which the data identified by *Identifier* is being collected.

#### Example

```
 <span style="color: silver;">-&gt; |</span> <span style="color: maroon;">PUTVAL &quot;testhost/interface/if_octets-test0&quot; interval=10 1179574444:123:456</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">0 Success</span>
```

#### Implemented by

  - [Exec](Plugin-Exec "wikilink") plugin
  - [UnixSock](Plugin-UnixSock "wikilink") plugin

-----

### PUTNOTIF

#### Synopsis

<strong>`PUTNOTIF`</strong>` [`*`OptionList`*`] `<strong>`message=`</strong>*`Message`*

#### Description

Submits a notification to the daemon which will then dispatch it to all plugins which have registered for receiving notifications.

The `PUTNOTIF` command is followed by a list of options which further describe the notification. The *message* option is special in that it will consume the rest of the line as its value. The *message*, *severity*, and *time* options are mandatory.

#### Options

Valid options are:

  - <strong>message</strong>=*Message* <span style="color: maroon;">(Required)</span>
    Sets the message of the notification. This is the message that will be made accessible to the user, so it should contain some useful information. As with all options: If the message includes spaces, it must be quoted with double quotes. This option is mandatory.
  - <strong>severity=failure</strong>|<strong>warning</strong>|<strong>okay</strong> <span style="color: maroon;">(Required)</span>
    Sets the severity of the notification. This option is mandatory.
  - <strong>time</strong>=*Time* <span style="color: maroon;">(Required)</span>
    Sets the time of the notification. The time is given as "epoch", i. e. as seconds since January 1st, 1970, 00:00:00. This option is mandatory.
  - <strong>host</strong>=*Hostname*
  - <strong>plugin</strong>=*Plugin*
  - <strong>plugin\_instance</strong>=*Plugin-Instance*
  - <strong>type</strong>=*Type*
  - <strong>type\_instance</strong>=*Type-Instance*
    These "associative" options establish a relation between this notification and collected performance data. This connection is purely informal, i. e. the daemon itself doesn't do anything with this information. However, websites or GUIs may use this information to place notifications near the affected graph or table. All the options are optional, but *plugin\_instance* without *plugin* or *type\_instance* without *type* doesn't make much sense and should be avoided.

#### Example

```
 <span style="color: silver;">-&gt; |</span> <span style="color: maroon;">PUTNOTIF type=temperature severity=warning time=1201094702 message=&quot;The roof is on fire!&quot;</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">0 Success</span>
```

#### Implemented by

  - [Exec](Plugin-Exec "wikilink") plugin
  - [UnixSock](Plugin-UnixSock "wikilink") plugin

-----

### FLUSH

#### Synopsis

<strong>`FLUSH`</strong>` [`<strong>`timeout`</strong>`=`*`Timeout`*`] [`<strong>`plugin`</strong>`=`*`Plugin`*` [...]] [`<strong>`identifier`</strong>`=`*`Ident`*` [...]]`

#### Description

Flushes all cached data older than *Timeout* seconds. If no timeout has been specified, it defaults to "−1" which causes all data to be flushed.

If the *plugin* option has been specified, only the *Plugin* plugin will be flushed. You can have multiple *plugin* options to flush multiple plugins in one go. If the *plugin* option is not given all plugins providing a flush callback will be flushed.

If the *identifier* option is given only the specified values will be flushed. This is meant to be used by graphing or displaying front-ends which want to have the latest values for a specific graph. Again, you can specify the *identifier* option multiple times to flush several values. If this option is not specified at all, all values will be flushed.

#### Example

```
 <span style="color: silver;">-&gt; |</span> <span style="color: maroon;">FLUSH plugin=rrdtool identifier=&quot;localhost/df/df-root&quot; identifier=&quot;localhost/df/df-var&quot;</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">0 Done: 2 successful, 0 errors</span>
```

#### Implemented by

  - [UnixSock](Plugin-UnixSock "wikilink") plugin

-----

### GETTHRESHOLD

  -
    ''This command has been *removed* in [version-5.0](version-5.0 "wikilink") due to changes in the threshold infrastructure\!''

#### Synopsis

<strong>`GETTHRESHOLD`</strong>` `*`Identifier`*

#### Description

Searched for a [threshold](threshold "wikilink") for [identifier](identifier "wikilink") and returns the configured limits if it is found. The response is a list of name-value-pairs, each pair on its own line (the number of lines is indicated by the status line – see above). Each name-value-pair is of the form “`key: value`”. Keys with undefined values are not returned at all.

#### Example

```
 <span style="color: silver;">-&gt; |</span> <span style="color: maroon;">GETTHRESHOLD &quot;myhost/cpu-0/cpu-idle&quot;</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">6 Threshold found</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">Type: cpu</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">Type Instance: idle</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">Warning Min: 5</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">Warning Max: 100</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">Failure Min: 1</span>
 <span style="color: silver;">&lt;- |</span> <span style="color: teal;">Failure Max: 120</span>
```

#### Implemented by

  - [UnixSock](Plugin-UnixSock "wikilink") plugin

## Abstraction layers

There are currently three libraries available which implement this protocol and provide a high level interface to the daemon.

### libcollectdclient

The *collectdclient* library was added in [version-4.6](version-4.6 "wikilink") and is installed automatically. It provides access to the daemon via this plain text protocol for C and C++ programs. Its main header file is [src/libcollectdclient/client.h](https://github.com/collectd/collectd/blob/main/src/libcollectdclient/client.h) (installed to the package include directory), which is hopefully straight forward.

### go-collectd

The [collectd.org/exec](https://godoc.org/collectd.org/exec) Go package makes it easy to write `PUTVAL` to `STDOUT`:

```
 import (
         "collectd.org/api"
         "collectd.org/exec"
 )

 vl := api.ValueList{/* … */}
 exec.Putval.Write(vl)
```

Alternatively, you can use the [collectd.org/format](https://godoc.org/collectd.org/format) Go package to write the metrics elsewhere, for example a UNIX socket:

```
 import (
         "io"

         "collectd.org/api"
         "collectd.org/format"
 )

 vl := api.ValueList{/* … */}

 var w io.Writer // e.g. UNIX socket
 f := format.NewPutval(w)
 f.Write(vl)
```

### Collectd::Unixsock

This *Perl* module provides a pure-Perl implementation of the above protocol. It is used for example by the contributed *collection3* script to *flush* values just before creating the graph. Documentation is available as inline-POD, which you can access using:

`perldoc Collectd/Unixsock.pm`

### collectd-unixsock.py

This *Python* module provides a pure-Python interface for the `LISTVAL` and `GETVAL` commands. The other commands should be easy to add to this module, too. This file can be found at [contrib/collectd-unixsock.py](https://github.com/collectd/collectd/blob/main/contrib/collectd-unixsock.py).
