NetCrusher is a java library that allows to test software service for failover.

NetCrusher
* emulates network failures
* emulates frozen connection
* supports both TCP and UDP
* supports multiple dynamic connections through the same proxy tunnel
* allows to check the state of connections
* allows to filter/dump data
* supports throttling (delay and/or throughput control)
* high perfomance (no excessive copying for TCP)
* garbage-less buffering
* supports IP4/IP6

NetCrusher is build on top of Java 8 NIO and has no external dependencies except [SLF4J](http://www.slf4j.org/).

* [Overview](Overview)
* [Performance](Performance)
* [Reactor](Reactor)
* [TcpCrusher](TcpCrusher)
* [DatagramCrusher](DatagramCrusher)
* [Filters](Filters)
* [Dumping](Dumping)
* [Throttling](Throttling)
* [Samples](Samples)
* [Command Line](CommandLine)

