| **Name:**         | Java plugin                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Type:**         | binding                                                                                                  |
| **Callbacks:**    | config, flush, init, log, notification, read, shutdown, write                                            |
| **Status:**       | supported                                                                                                |
| **FirstVersion:** | [4.7](Version-4.7 "wikilink")                                                                            |
| **Copyright:**    | *2009* Florian Forster                                                                                   |
| **License:**      | GPLv2                                                                                                    |
| **Manpage:**      | *collectd.conf(5)*, [collectd-java(5)](http://collectd.org/documentation/manpages/collectd-java.5.shtml) |
| See also:         | [List of Plugins](Table-of-Plugins "wikilink")                                                           |

The **Java plugin** embeds a *Java virtual machine* (JVM) into *collectd* and exposes the *application programming interface* (API) to Java programs. This allows to write own plugins in the popular language, which are then loaded and executed by the daemon without the need to start a new process and JVM every few seconds. Java classes written for the *Java* plugin are therefore more powerful and efficient than scripts executed by the [Exec](Plugin-Exec "wikilink") plugin.

This plugin is a *generic plugin*, i.e. it cannot work without configuration, because there is no reasonable default behavior. Please read [the *Plugin java* section](http://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_java) of the *collectd.conf(5)* manual page for an in-depth description of the plugin's configuration. The programming interface is documented in detail in the [collectd-java(5)](http://collectd.org/documentation/manpages/collectd-java.5.shtml) manual page.

The [*JavaDoc* documentation of the API](http://collectd.org/documentation/javadoc/) is available.

## Synopsis

```
 <Plugin "java">
   JVMArg "-verbose:jni"
   JVMArg "-Djava.class.path=/opt/collectd/lib/collectd/bindings/java"
   LoadPlugin "org.collectd.java.Foobar"
   <Plugin "org.collectd.java.Foobar">
     # To be parsed by the plugin
   </Plugin>
 </Plugin>
```

## Dependencies

  - *Java Native Interface* (JNI) / `libjvm`

## See also

  - [*JavaDoc* documentation of the API](http://collectd.org/documentation/javadoc/)
  - [GenericJMX plugin](Plugin-GenericJMX "wikilink")
  - [bindings/java/org/collectd/java/JMXMemory.java](https://github.com/collectd/collectd/blob/main/bindings/java/org/collectd/java/JMXMemory.java) – sample file to query memory usage via *JMX*
  - [jcollectd](jcollectd "wikilink")
