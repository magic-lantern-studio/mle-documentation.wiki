This page discusses how to build the Magic Lantern SDK for MacOS platforms using the C++ implementation. Two build environments are being supported:

1. Qt Creator Project
2. Apple Xcode Project

## Table of Contents
* [Dependencies](#dependencies)
* [Assumptions](#assumptions)
* [Environment Variables](#environment-variables)
* [Details](#details)
  * Setup Build Environment
    * [Common Build Environment](#common-build-environment)
    * [Install Eclipse IDE for C/C++ Developers](#install-eclipse-ide-for-cc-developers)
    * [Install Coin 3D](#install-coin-3d)
    * [Install FreeImage](#install-freeimage)
    * [Install log4cxx](#install-log4cxx)
    * [Add SSH key to Github Account](#add-ssh-key-to-github-account)
    * [Retrieve the Source](#retrieve-the-source)
  * Build SDK Source Code
    * [Build the Core util Library for Tools](#build-the-core-util-library-for-tools)
    * [Build the Core math Libraries](#build-the-core-math-libraries)
    * [Build the Digital Workprint Libraries](#build-the-digital-workprint-libraries)
    * [Build the Digital Playprint Libraries](#build-the-digital-playprint-libraries)
    * [Build the Digital Playprint Runtime Library for Tools](#build-the-digital-playprint-runtime-library-for-tools)
    * [Build the Mastering Library and Tools](#build-the-mastering-library-and-tools)
    * [Build the Magic Lantern Runtime Engine Libraries](#build-the-magic-lantern-runtime-engine-libraries)
    * [Build the Magic Lantern Loader Libraries](#build-the-magic-lantern-loader-libraries)

# Dependencies

The MacOS build of the Magic Lantern SDK has the following dependencies:

* Apple Xcode - [Installation](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-MacOS-Apple-Silicon#install-xcode)
* Homebrew - [Installation](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-MacOS-Apple-Silicon#install-homebrew)
* Cmake - [Installation](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-MacOS-Apple-Silicon#install-cmake)
* Ninja - [Installation](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-MacOS-Apple-Silicon#install-ninja)
* Google **repo** command

## Qt Build Dependencies

In addition to the above dependencies, the following tools and SDK are required if you choose to build using the Qt platform.

* Qt Creator
* Qt 5.15.x Development Kit


## Install Qt Tools

Use [this page](https://github.com/magic-lantern-studio/mle-documentation/wiki/Qt5.x-Build-Environment-on-MacOS-Apple-Silicon) to install the Qt5.x Build Environment.

## Install repo

Install Google Repo command using _**homebrew**_.

`````
brew install repo
`````

By default, **repo** will be installed in _/opt/homebrew/bin/repo_

# Assumptions

These instructions assume the following 

  * You already know how to use the MacOS platform.
  * You already know how to install packages in MacOS using **Homebrew**.
  * You already know how to use the Apple Xcode IDE and command-line tools.
  * You already know how to us the Qt Creator IDE.
  * You already know how to use Git.
  * The Magic Lantern software has been downloaded into the _"~/Projects/MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"~/Projects/MagicLantern"_.

# Environment Variables

## MLE_HOME Environment Variable

Set the variable MLE_HOME to reference the home of the Magic Lantern source. This document assumes that it is set to "$HOME/Projects/MagicLanternStudio".

## MLE_ROOT Environment Variable

Set the variable MLE_ROOT to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to "/opt/MagicLantern".

## MLE_WORKPRINTS Environment Variable

Set the variable MLE_WORKPRINTS to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to $HOME/Projects/MagicLanternStudio.

The Magic Lantern Studio assumes that the Digital Workprints will be located under the $MLE_WORKPRINTS/workprints directory.

# Details

## Retrieve the Source

Using the Google 'repo' command, retrieve the Magic Lantern source:

`````
$ mkdir Github-MagicLantern
$ cd Github-MagicLantern
$ repo init -u git@github.com:magic-lantern-studio/mle-manifests
$ repo sync
`````

After the source code has been retrieved, it is necessary to stage the $MLE_HOME directory. To do this, links will be created from the MLE_HOME directory to the downloaded source located in Github-MagicLantern. Run the following script in the Github-MagicLantern directory:

`````
$ ./mle-core-env/bin/scripts/stagemle.sh
`````

## Qt Creator Projects

To build the Magic Lantern components using the Qt CtCreator C/C++ toolchain, use the following instructions.

## Xcode Projects

The following Xcode projects are available for building the Magic Lantern SDK.

### **Build the Core _util_ Library for Tools**

These instructions build the Core util libraries for the Magic Lantern Studio tools using the Apple Xcode IDE.

  * Xcode Project: _"$MLE_HOME/Core/util/mac/build/mlutil/mlutil.xcodeproj"_

Import the above Xcode project by selecting **"File->Open..."**. This will bring up a *Open* dialog where you can navigate to the above **mlutil.xcodeproj** file. After selecting this project file, choose the **Open** button.

In the *Xcode* drop-down menu, select **"Product->Build"** to build the _libmlutil.dylib_ dynamic library. If successful, the library and public header files will be installed in $MLE_ROOT.

The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlutil.dylib**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

### **Build the Core _math_ Libraries**

These instructions build the Core math libraries for the Magic Lantern Studio tools and SDK.

  * Xcode Project: _"$MLE_HOME/Core/math/mac/mlmath.xcodeproj"_

Import the above Xcode project by selecting **"File->Open..."**. This will bring up a *Open* dialog where you can navigate to the above **mlmath.xcodeproj** file. After selecting this project file, choose the **Open** button.

In the *Xcode* drop-down menu, select **"Product->Build"** to build the _libmlmath.dylib_ dynamic library. If successful, the library and public header files will be installed in $MLE_ROOT.

The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlmath.dylib**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.