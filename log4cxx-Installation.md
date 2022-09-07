This page describes how to install the **log4cxx** library.

# Resources

* [Apache log4cxx Documentation](https://logging.apache.org/log4cxx/latest_stable/)

# Build Instructions

## Retrieve the Source

Obtain the source from Github. Use the _**latest_stable**_ branch.

~~~~~
$ git clone git@github.com:apache/logging-log4cxx.git
$ cd logging-log4cxx
$ checkout latest_stable
~~~~~

## Build the Source

Build and install the source.

~~~~~
$ cd logging-log4cxx
$ mkdir build
$ cd build
$ ccmake ..
$ make
$ sudo make install
~~~~~