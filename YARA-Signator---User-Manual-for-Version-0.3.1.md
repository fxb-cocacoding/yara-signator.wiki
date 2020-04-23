# Getting Started:

In this section we show all the information that is needed to build a working copy of YARA-Signator and 

## Installation guidelines:

You need to build the following software:

### YARA:

`yara and yarac, version 3.8.0`
We plan to support recent versions, but currently not possible

### Capstone Daemon:

`capstone_daemon, version 0.3.0`
Here the versioning should not be a problem, feel free to open bug reports either here

When you compiled all the software, you can start with the building process of YARA-Signator.

No installation a la `make install` is necessary, you can do that in some folders as you have to provide URIs to the executables in the YARA-Signator configuration file.