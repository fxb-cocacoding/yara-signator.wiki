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

`yara-signator 0.3.1`

Then you can finally build YARA-Signator:

```
git clone https://github.com/fxb-cocacoding/yara-signator.git
cd yara-signator
mvn package
```

The software is now usable and the binary package is located in the folder `target`.

No installation a la `make install` is necessary, you can do that in some folders as you have to provide URIs to the executables in the YARA-Signator configuration file.


## First steps:

Check this section to see how to get your first YARA-Rules!


### Input data:

You need proper input reports. Currently we only support smda reports. See how to get properly formatted input reports at section _How to generate Disassembly Reports_.

When you have your stack of input reports, be sure to have a folder where all the reports are located in. Again, it is very important that very report has a correct `malpedia_filepath` and `family` entry containing the name in a format like `win.citadel`. If you are not sure if your reports are formatted correctly, check the example reports in the unit test resource directory in the smda-report repository.

The folder full of smda reports can contain subdirectories etc. but be sure to place only valid smda reports and no other files (check your hidden files) there.

Feel free to ask for help or open a ticket if the input files are not readable. If the ticket is useless we can still just remove it. The process is kind of tricky and we work on that to make it more user-friendly.


### Configuration:

See this example configuration file to try to get a first impress of how to use YARA-Signator. To see all possible configurations, check out _Configuration of YARA-Signator_.

```
example config file
```

The following points need to be customized to fit to your installation and/or environment:

# Operating Systems and Platforms.

Currently only recent or popular Linux distributions are supported. We develop on Gentoo Linux systems and test on Ubuntu, so these are in fact the best tested distributions. But there should be no problems using any other distribution from Arch over Debian to RedHat or CentOS.

Windows or macOS support is not planed.