NetCrusher command line tools can be used for manual QA.

# Run

Download [redistributable package](http://repo1.maven.org/maven2/com/github/netcrusherorg/netcrusher-core/0.10/netcrusher-core-0.10-dist.tar.gz)

Usage:
```
$ ./run-tcp-crusher.sh 127.0.0.1:12345 google.com:80
[22:37:42.171] INFO  TcpCrusher </127.0.0.1:12345>-<google.com/74.125.232.225:80> is open
# Version: 0.10
# Print `HELP` for the list of the commands
# enter the command in the next line
```

# Run with Maven

Maven mode can be used when all you can is to download Maven artifacts from repository. 

These script files should be recreated on the target host:
https://github.com/NetCrusherOrg/netcrusher-java/tree/master/core/src/config/run-mvn

Usage:
```
$ ./mvn-tcp-crusher.sh 127.0.0.1:12345 google.com:80
[22:37:42.171] INFO  TcpCrusher </127.0.0.1:12345>-<google.com/74.125.232.225:80> is open
# Version: 0.10
# Print `HELP` for the list of the commands
# enter the command in the next line
```

