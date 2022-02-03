The official source code for Coin 3D resides on Github (https://github.com/coin3d/coin). However, Wizzer Works has forked this source to https://github.com/magic-lantern-studio/coin in order to control the integrity of the software that works with Magic Lantern. Modifications to Coin source code are managed in a separate branch called _magiclantern_.

> ℹ️ Note: Magic Lantern is now using Coin v4.0.0 and support for version 3.1.3 has been deprecated.

## Table of Contents
* [Coin 3D for Linux](#coin-3d-for-linux)
  * [Building from Coin3D Github Project](#building-from-coin3d-github-project)
  * [Building from tar Package](#building-from-tar-package)
  * [Building from Mercurial Repositories](#building-from-mercurial-repositories)
  * [Linux Coin 3D GUI Libraries](#linux-coin-3d-gui-libraries)
* [Coin 3D for Windows](#coin-3d-for-windows)
  * [Building from Coin3D Github Project](#building-from-coin3d-github-project)
* [Coin 3D Documentation](#coin-3d-documentation)

# Coin 3D for Linux
This section describes how to build Coin 3D for the Ubuntu 16.04 LTS operating system. There are two approaches that may be taken:

1. Build from Coin3D Github project sponsored by Wizzer Works (https://github.com/magic-lantern-studio/mle-coin3d).
2. Build from the original source code tar package distribution.

The first approach is strongly recommended because it is based on the tar package distribution from the last official release, prior to moving the source to the open source community. The Wizzer Works code base also contains all the modifications made to work with the Magic Lantern Inventor and Rehearsal Player targets.

The official Github source code has moved to the the CMake toolchain. The Autoconf build environment is not being supported and may be broken.

-----

## Building from Coin3D Github Project
The build instructions for the Linux Platform can be found at [Coin3D Build Instructions For Linux](https://github.com/magic-lantern-studio/mle-coin3d/wiki/Coin3D-Build-Instructions-For-Linux).

> This is the preferred method since the Github project source does not require any modifications
> to work with Magic Lantern components.

-----

## Building from tar Package
The Coin 3D package can be downloaded from the Github mle-coin3d account: https://github.com/magic-lantern-studio/mle-coin3d/releases. The package is *Coin-3.1.3.tar.gz*.

### Unpack the tar File
Do the following to extract the source:

~~~~
tar -xvzf Coin-3.1.3.tar.gz
~~~~

### Make Magic Lantern Modifications
Modify the source by making modifications documented [here](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-3.1.3-Modifications).

### Patch files
The version of g++ distrubuted with Ubuntu 14.04 does not cleanly compile the Coin 3.1.3 source. Use the following patches to rectify this issue.

#### Patch SbBasic.h
In *"include/Inventor/SbBasic.h"*, add the folling **#include** reference:

~~~~
#include <Inventor/C/errors/debugerror.h>
~~~~

#### Patch freetype.cpp
In *"src/fonts/freetype.cpp"*, add the following** #include** reference at line 49:

~~~~
#include <cstdlib>
~~~~

Do this right before the **extern "C"** code.

### Configure the Build Directory
Build the libraries and distribution elements (i.e. documentation) in a separate directory. Be sure to enable the HTML and man page generation.

~~~~
mkdir coin-build
cd coin-build
../Coin-3.1.3/configure --enable-html --enable-man
~~~~

### Build the Coin Library
Build the Coin library, libCoin.so:

~~~~
make
~~~~

### Install the Coin Library
To install the library, header files and documentation, do the following:

~~~~
make install
~~~~

The library will be installed in */usr/local/lib/libCoin.so*. The header files will be installed in the */usr/local/include* directory. HTML pages are populated in the */usr/local/share/doc/coin/html* directory. The manual pages are installed into */usr/local/man*.

-----

## Linux Coin 3D GUI Libraries

Coin 3D supports Graphical User Interface libraries for Linux. These are

* SoXt - A GUI library for X11 Motif
* SoQt - A cross-platform GUI library

These libraries may be built by following the corresponding build instructions:

* [[SoXt Build Instructions for Linux]]
* [[SoQt Build Instructions for Linux]]

-----

# Coin 3D for Windows
This section describes how to build Coin 3D for the Windows platform. Magic Lantern is currently using Coin 4.0.0.

-----

## Building from Coin3D Github Project
The build instructions for the Windows Platform can be found at [Coin 4.0.0 Build Instructions For Windows](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows).

> This is the preferred method since the Github project source requires modifications (see [Coin 4.0.0 Modifications](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-4.0.0-Modifications))
> to work with Magic Lantern components.

-----

## Windows Coin 3D GUI Libraries
TBD.

-----

# Coin 3D Documentation

Documentation for the Coin API may be found on Github at https://coin3d.github.io/Coin/html/.