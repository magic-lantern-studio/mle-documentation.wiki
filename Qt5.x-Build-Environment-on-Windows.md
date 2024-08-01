To get Qt 5.15.x working on your Windows 10 platform and, in addition, set up all required software to properly work together, use these QuickStart instructions.

> [!Note]
> Unfortunately the current Qt installer no longer supports Qt5, so we have to build it from scratch.

## Table of Contents
* [Download Qt 5.15 Source](#download-qt-515-source)
* [Build Qt 5.15](#build-qt-515)
  * [Build Dependencies](#build-dependencies)
  * [Stage Source](#stage-source)
  * [Quick Build Overview](#quick-build-overview)
    * [Configure the Build](#configure-the-build)
    * [Build the Source](#build-the-source)
* [Configure Qt Creator](#configure-qt-creator)
* [Qt 5.15 Documentation](#qt-515-documentation)

# Download Qt 5.15 Source

Download the _qt-everywhere-opensource-src-5.15.14.zip_ package from [Qt Downloads](https://download.qt.io/official_releases/qt/5.15/5.15.14/single/) for version 5.15.14.

Also download and install the QtCreator IDE tool which can be obtained from this [URL](https://www.qt.io/offline-installers).

# Build Qt 5.15

Instructions for building the Qt 5.15 open source can be found on [Windows Building](https://doc.qt.io/qt-5/windows-building.html) wiki.

## Build Dependencies

The build dependencies are discussed on [Windows Requirements](https://doc.qt.io/qt-5/windows-requirements.html) wiki.

## Stage Source

In your working directory, unzip the _qt-everywhere-opensource-src-5.15.14.zip_ package. Note that this is an extremely large package, so you will need a considerable amount of disk space to build this source. The source will be in unzipped into the **qt-everywhere-src-5.15.14** directory.

>[!Note]
> Use **C:\Qt** as the working directory. Then move or rename the **qt-everywhere-src-5.15.14** directory to **Qt-5.15.14**. Just make sure the working directory doesn't contain any spaces. So the downloaded, unzipped source should now be located in **C:\Qt\Qt-5.15.14**.

## Quick Build Overview

From the **README** file:

~~~~~
Open a command prompt.
Ensure that the following tools can be found in the path:
* Supported compiler (Visual Studio 2012 or later,
   MinGW-builds gcc 4.9 or later)
* Perl version 5.12 or later   [http://www.activestate.com/activeperl/]
* Python version 2.7 or later  [http://www.activestate.com/activepython/]
* Ruby version 1.9.3 or later  [http://rubyinstaller.org/]

cd <path>\<source_package>
configure -prefix %CD%\qtbase <license> -nomake tests
nmake // jom // mingw32-make

To accelerate the bootstrap of qmake with MSVC, it may be useful to pass
"-make-tool jom" on the configure command line. If you do not use jom,
adding "/MP" to the CL environment variable is a good idea.
~~~~~

Use the provided [qt5vars.cmd](files/qt5vars.cmd) Windows command script to set up the variables for building Qt using Microsoft Visual Studio 2017 Community edition. This script assumes that the source has been staged in **C:\Qt\Qt-5.15.14** directory and is targeting the x64 architecture.

### Configure the Build

Establish the build configuration:

~~~~~
cd C:\Qt\Qt-5.15.14
configure -nomake examples -nomake tests -opensource -prefix %CD%\qtbase
~~~~~

### Build the Source

Now build the source:

~~~~~
nmake
~~~~~

>[!Note]
> You may run into build issues with the _qtconnectivity_ module. You can skip this module by re-configuring the build with "**-skip qtconnectivity**".
> For example: _configure -nomake examples -nomake tests -skip qtconnectivity -opensource -prefix %CD%\qtbase_
>
> You can use this approach to skip building any of the Qt modules.

The artifacts for the build will be found in _C:\Qt\Qt-5.15.14\qtbase_ **lib**, **bin** and **include** directories.

# Configure Qt Creator

All required software components should now be installed. It's time to collect everything into the build Kit.

1. Run QtCreator (typically, it is in _C:\Qt\qtcreator-14.0.0_).
2. Open Preferences.
3. Select the “CMake” tab. Manually add a new entry in "Tools".
4. Select the “Kits” tab.
5. Open “Qt Versions”. Click the button “Link with Qt…”. Your Qt installation path should be _C:\Qt_.
6. Hit “Apply” before jumping to the next page.
7. Open the “Kits” tab.
8. Manually add new Qt5x kit. You may name it initially, like Qt 5.15.14 (_C:\Qt\Qt-5.15.14\qtbase\bin\qmake.exe_).
9. For your newly created kit, you need to select C/C++ Compiler Apple Clang (arm64); Qt version — one that you’ve set previously; and CMake tool from the brew: “Cmake via brew”; CMake generator: “Ninja”.

# Qt 5.15 Documentation

Online documentation for Qt 5.15 on Windows can be found at [Qt Windows](https://doc.qt.io/qt-5/windows.html).