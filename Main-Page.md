Welcome to the Wiki of [collectd](http://collectd.org/), the system statistics collection daemon.

## ![Icon-Txt.png](Icon-Txt.png "Icon-Txt.png") Documentation for users

**Articles**

  - Introduction
      - [First-steps](First-steps "wikilink") with collectd
      - [Networking-introduction](Networking-introduction "wikilink")
  - Advanced topics
      - [Inside-the-RRDtool-plugin](Inside-the-RRDtool-plugin "wikilink")
      - [Notifications-and-thresholds](Notifications-and-thresholds "wikilink")
      - [Chains](Chains "wikilink"): The filter mechanism
      - [V4-to-v5-migration-guide](V4-to-v5-migration-guide "wikilink")
      - [Core-files](Core-file "wikilink"): How to debug crashes
      - [Troubleshooting](Troubleshooting "wikilink"): Common pitfalls and their solutions

**Current versions** *(→ [See all](List-of-versions "wikilink"))*

  - [Version-5.12](Version-5.12 "wikilink")
  - [Version-5.11](Version-5.11 "wikilink")

**Lists**

  - [Table-of-Plugins](Table-of-Plugins "wikilink")
  - [Table-of-Matches](Table-of-Matches "wikilink")
  - [Table-of-Targets](Table-of-Targets "wikilink")
  - [List-of-manual-pages](List-of-manual-pages "wikilink")
  - [List-of-front-ends](List-of-front-ends "wikilink")

## ![Icon-New.png](Icon-New.png "Icon-New.png") Featured plugin

![Java-memory-eden-space.png](Java-memory-eden-space.png "Java-memory-eden-space.png") The **[GenericJMX plugin](Plugin-GenericJMX "wikilink")** reads *Managed Beans* (MBeans) from an *MBeanServer* using JMX. The plugin is written in Java and requires the [Java plugin](Plugin-Java "wikilink") to function.

The *Java Management Extensions* (JMX) is a generic framework to provide and query various management information. The interface is used by the *Java Virtual Machine* (JVM) to provide information about the memory used, threads and so on. These basic performance values can therefore be collected for every Java process without any support in the Java process itself.

Advanced Java processes can use the JMX interface to provide performance information themselves. The *Apache Tomcat* application server, for example, provides information on the number of requests processed, the number of bytes sent, processing time, and thread counts.

[Read more …](Plugin-GenericJMX "wikilink")

## ![Icon-Users.png](Icon-Users.png "Icon-Users.png") Get involved

  - [Add features](Roadmap "wikilink")
  - [Community calls bi-weekly](Community-calls "wikilink")
  - [Improve documentation](:Category:Documentation "wikilink")
  - [Add missing documents to the wiki](:Special:WantedPages "wikilink")
  - [Add example configs](:Category:Example-config "wikilink")
  - [Extend existing pages](:Category:Needs-Info "wikilink")
  - [Help out at exhibitions or give talks](Events "wikilink")

## ![Icon-Development.png](Icon-Development.png "Icon-Development.png") Development information

**Infrastructure**

  - [Roadmap](Roadmap "wikilink")
  - [Repository](Repository "wikilink")
  - [Mailing-list](Mailing-list "wikilink")
  - [:Category:No-Example-Graph](:Category:No-Example-Graph "wikilink")
  - [Contribution-Appreciation-Program](Contribution-Appreciation-Program "wikilink")

**Code / architecture documentation**

  - [Plugin-architecture](Plugin-architecture "wikilink")
  - [Build-system](Build-system "wikilink")
  - [Naming-schema](Naming-schema "wikilink")
  - [Coding-style](Coding-style "wikilink")
  - [Submitting-patches](Submitting-patches "wikilink")
  - [:Category:Development](:Category:Development "wikilink")
