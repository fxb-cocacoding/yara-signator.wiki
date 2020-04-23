# Getting Started:

In this section we show all the information that is necessary to build a working copy of YARA-Signator and its ingredients.

## Installation guidelines:

You need to build the following software:

### JAVA:

`oracle-jdk-bin-1.8`

This is the tested version we used, but we try to support all major JAVA versions and vendors. Feel free to use IBM/Oracle/OpenJDK/IceTeaJDK in every version >= 8 and open a bug report if the recent version is not supported. JAVA support issues will be handled with priority!

The installation of JAVA is recommended via packetmanager of your distribution.


### Maven:

To build this project you need maven. Install it via packetmanager of your distribution.


### YARA:

`yara and yarac, version 3.8.0`

We plan to support recent versions, but currently a fix would lead to a lot of changes at the code basis. We fix this when we have time for it.

https://virustotal.github.io/yara/


### Capstone Daemon:

`capstone_daemon, version 0.3.0`

Here the versioning should not be a problem, feel free to open bug reports either here or if the problem is more specific to capstone_daemon, open them there.

See the installation details here:
https://github.com/fxb-cocacoding/capstone_server


### PostgreSQL:

`postgres-11`

You need a working instance of PostgreSQL, at least version 11. Version 11 is tested and an example configuration can be found in section _PostgreSQL Configuration_. 

The installation of PostgreSQL is recommended via packetmanager of your distribution.


### java2yara:

`java2yara 0.3.0`

You need a copy of the library java2yara to build YARA-Signator.

```
git clone https://github.com/fxb-cocacoding/java2yara.git
cd java2yara
mvn package
mvn install:install-file -Dfile=target/java2yara-0.3.0-SNAPSHOT.jar -DpomFile=pom.xml
```

See more information on the page of the project:

https://github.com/fxb-cocacoding/java2yara.git


### smda-reader:

`smda-reader 0.3.0`

You need a copy of the library smda-reader to build YARA-Signator.

```
git clone https://github.com/fxb-cocacoding/smda-reader.git
cd smda-reader
mvn package
mvn install:install-file -Dfile=target/smda-reader-0.3.0-SNAPSHOT.jar -DpomFile=pom.xml
```

See more information on the page of the project:

https://github.com/fxb-cocacoding/smda-reader.git


### YARA-Signator:

Then you can finally build YARA-Signator:

```
git clone https://github.com/fxb-cocacoding/yara-signator.git
cd yara-signator
mvn package
```

### A few last words before usage

The software is now usable and the binary package is located in the folder `target`.

No installation a la `make install` is necessary, you can do that in some folders as you have to provide URIs to the executables in the YARA-Signator configuration file.

