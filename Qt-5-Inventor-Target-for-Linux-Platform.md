This documentation discusses how to set up a Qt Inventor Target for the Ubuntu 22.04 LTS 64-bit platform. The Qt Inventor Target utilizes the Coin and SoQt libraries from the Coin3D platform.

# Table of Contents

* [Install Qt 5](#install-qt-5)
* [Install Coin 3D](#install-coin-3d)
* [Build Generic Linux Modules](#build-generic-linux-modules)
* [Build Qt Target Parts](#build-qt-target-parts)

# Install Qt 5

The easiest way to install Qt 5 is to use the "apt" command.

`````
$ sudo apt install qt
`````

# Build Qt 4.8.7 from Source [deprecated]

This information describes how to build Qt 4.8.7 from scratch.

## Download Qt 4.8.7

Download the Qt 4.8.7 open source, _qt-everywhere-opensource-src-4.8.7.tar_, package from [here](https://www.qt.io/download). You will need an account with Qt to obtain the open source.

You will need to build the Qt 4.8.7 open source first and then install it to known location that can be used by the Qt toolchain.

### Unpack Qt 4.8.7 SDK

Unpack the qt-everywhere-opensource-src-4.8.7.tar package by doing the following:

```
mkdir <workspace>
cd <workspace>
tar -xvf qt-everywhere-opensource-src-4.8.7.tar
```

\<workspace\> is the directory where you plan to build the Qt source. The directory, _qt-everywhere-opensource-src-4.8.7_, will be created.

### Build Qt 4.8.7 SDK

Build instructions may be found in the HTML file _doc/html/installation.html_. Build the Qt 4.8.7 SDK by doing the following:

```
cd qt-everywhere-opensource-src-4.8.7
./configure -prefix $HOME/bin/Qt/4.8.7
```
Type 'o' to use the Open Source Edition. Then type 'yes' to accept the license agreement.

This will create a build configuration that should install the build artifacts under $HOME/bin/Qt/4.8.7. You can now run:

```
make
```

### Install Qt 4.8.7 SDK

Install the SDK by using:

```
make install
```

# Install Coin 3D

Coin and SoQt are requirements for building and running the Rehearsal Player on a Linux platform. Instructions for building these dependencies can be found at

* Coin v4: [Coin3D Build Instructions For Linux](https://github.com/magic-lantern-studio/mle-coin3d/wiki/Coin3D-Build-Instructions-For-Linux)
* SoQt v1.6.0: [Coin3D SoQt Build Instructions For Linux](https://github.com/magic-lantern-studio/mle-SoQt/wiki/Coin3D-SoQt-Build-Instructions-For-Linux)

# Build Generic Linux Modules

# Build Qt Target Parts
