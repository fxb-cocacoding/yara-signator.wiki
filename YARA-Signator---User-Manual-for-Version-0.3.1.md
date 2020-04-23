# Getting Started:

In this section we show all the information that is necessary to build a working copy of YARA-Signator and its ingredients.

## Installation guidelines:

You need to build the following software:

### JAVA:

`oracle-jdk-bin-1.8`

This is the tested version we used, but we try to support all major JAVA versions and vendors. Feel free to use IBM/Oracle/OpenJDK/IceTeaJDK in every version >= 8 and open a bug report if the recent version is not supported. JAVA support issues will be handled with **priority**!

### YARA:

`yara and yarac, version 3.8.0`

We plan to support recent versions, but currently not possible

### Capstone Daemon:

`capstone_daemon, version 0.3.0`

Here the versioning should not be a problem, feel free to open bug reports either here

### PostgreSQL:

`postgres-11`

You need a working instance of PostgreSQL, at least version 11. Version 11 is tested and an example configuration can be found in section _PostgreSQL Configuration_. 

When you compiled all the software, you can start with the building process of YARA-Signator.

No installation a la `make install` is necessary, you can do that in some folders as you have to provide URIs to the executables in the YARA-Signator configuration file.