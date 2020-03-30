This documentation discusses how to set up a Qt Inventor Target for the Ubuntu 16.04 LTS 64-bit platform. The Qt Inventor Target utilizes the Coin and SoQt libraries from the Coin3D platform. Note that the SoQt library is still dependent on Qt version 4.8.7 and is not compatible with Qt version 5.3.1.

# Table of Contents

* [Install Qt](#install-qt)
  * [Download Qt](#download-qt)
  * [Build Qt](#build-qt)
    * [Unpack Qt 4.8.7 SDK](#unpack-qt-487-sdk)
    * [Build Qt 4.8.7 SDK](#build-qt-487-sdk)
    * [Install Qt 4.8.7 SDK](#install-qt-487-sdk)
* [Install Coin 3D](#install-coin-3d)
* [Build Generic Linux Modules](#build-generic-linux-modules)
* [Build Qt Target Parts](#build-qt-target-parts)

# Install Qt

## Download Qt

Download the Qt 4.8.7 open source, _qt-everywhere-opensource-src-4.8.7.tar_, package from [here](https://www.qt.io/download). You will need an account with Qt to obtain the open source.

## Build Qt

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

* Coin v3.1.3: [Coin3D Build Instructions For Linux](https://github.com/magic-lantern-studio/mle-coin3d/wiki/Coin3D-Build-Instructions-For-Linux)
* SoQt v1.5.0: [Coin3D SoQt Build Instructions For Linux](https://github.com/magic-lantern-studio/mle-SoQt/wiki/Coin3D-SoQt-Build-Instructions-For-Linux)

# Build Generic Linux Modules

# Build Qt Target Parts
