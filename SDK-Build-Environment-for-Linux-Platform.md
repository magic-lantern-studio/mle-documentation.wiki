This page discusses how to build the Magic Lantern SDK for Linux platforms using the C++ implementation.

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
  * Build Studio Source Code
    * [Build the Magic Lantern SDK Properties Distribution](#build-the-magic-lantern-sdk-properties-distribution)
    * [Build the Magic Lantern SDK Roles](#build-the-magic-lantern-sdk-roles)
    * [Build the Magic Lantern SDK Mediarefs](#build-the-magic-lantern-sdk-mediarefs)
    * [Build the Magic Lantern SDK Sets](#build-the-magic-lantern-sdk-sets)
    * [Build the Magic Lantern SDK Stages](#build-the-magic-lantern-sdk-stages)
    * [Build the Magic Lantern SDK Actors](#build-the-magic-lantern-sdk-actors)
    * [Build the Magic Lantern Authoring Toolkit](#build-the-magic-lantern-authoring-toolkit)
    * [Build the Magic Lantern Loader Libraries](#build-the-magic-lantern-loader-libraries)
* [Unit Testing](#unit-testing)
* [Rehearsal Player](#rehearsal-player)

## Dependencies

The Linux build of the Magic Lantern SDK has the following dependencies:

  1. Ubuntu 22.04 LTS 64-bit operating system.
     * Ubuntu 18.04 LTS 64-bit operating system is no longer supported.
  2. Eclipse IDE for C/C++ Developers (Oxygen Release 4.7.0)
      * Instructions assume that the installation directory is _~/bin/eclipse_.
      * The most recent version can be found at http://www.eclipse.org/downloads/.
  3. GNU g++ toolchain (_sudo apt-get install g++_).
  4. Java Ant toolchin
  5. Version 4.0.0 of **Coin 3D** is built and installed. 
      * Instructions assume that the installation directory is _~/bin/Coin3D_. 
      * Coin3D is an implementation of the SGI Inventor framework. It is required by the Magic Lantern Rehearsal Player. 
      * The most recent version can be found at https://github.com/magic-lantern-studio/coin.
      * To build the source, use the instructions on [[Building Coin]]. 
  6. Version 1.4.0 of **SoXt** is built and installed. 
      * Instructions assume that the installation directory is _~/bin/Coin3D_. 
      * The most recent version can be found at https://github.com/magic-lantern-studio/soxt.
      * To build the source, use the instructions on [SoXt 1.4.0 Build environment](https://github.com/magic-lantern-studio/soxt/wiki/SoXt-1.4.0-Build-Environment). 
  7. Version 3.18.0 of **FreeImage**
      * Instructions assume that the installation directory is _~/bin/FreeImage_. 
      * The most recent version can be found at https://github.com/magic-lantern-studio/freeimage.

> [!Note]
>
> Dependency on version 8.6.4.1 of **ActiveTcl** from _ActiveState_ has been deprecated. Python is now required for mastering Digital Workprints.

## Assumptions

These instructions assume the following 

  * You already know how to bring up the Ubuntu 22.04 LTS 64-bit host development platform.
  * You already know how to install packages in Ubuntu using the _apt-get_ utility.
  * You already know how to use the Eclipse for C/C++ Development IDE.
  * You already know how to use Git.
  * The Magic Lantern software has been downloaded into the _"~/Projects/MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"~/Projects/MagicLantern"_.

## Environment Variables

### **_MLE_HOME_ Environment Variable**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"$HOME/Projects/MagicLanternStudio"_. 

### **_MLE_ROOT_ Environment Variable**

Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"/opt/MagicLantern"_. 

### **_MLE_WORKPRINTS_ Environment Variable**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _$HOME/Projects/MagicLanternStudio_. 

The Magic Lantern Studio assumes that the Digital Workprints will be located under the _$MLE_WORKPRINTS/workprints_ directory. 

### **_TCL_HOME_ Environment Variable** [Deprecated]

Set the **TCL_HOME** variable to the installation directory for _ActiveTcl_. For these instructions, use _~/bin/ActiveTcl-8.6_. 

### **_COINDIR_ Environment Variable**

Set the **COINDIR** variable to the installation directory for _Coin3D_. For these instructions, use _~/bin/Coin3D_. 

### **_FREEIMAGEDIR_ Environment Variable**

Set the **FREEIMAGEDIR** variable to the installation directory for _FreeImage_. For these instructions, use _~/bin/FreeImage/Dist_. 

## Details

To build the Magic Lantern components using the Eclipse C/C++ toolchain, use the following instructions.

* * *

### **Common Build Environment**

Start by installing the [Common Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Common-Build-Environment-for-Linux-Platform).

* * *

### **Install Eclipse IDE for C/C++ Developers**

The Eclipse development toolchain needs to be installed on the Ubuntu host development platform:

  1. tar -xvzf eclipse-inst-jre-linux64.tar.gz -C ~/bin
  2. cd ~/bin/eclipse-installer
  3. ./eclipse-inst
  4. Choose "Eclipse IDE for C/C++ Developers" from the list of choices in **eclipseinstaller** dialog.
  5. Modify the configuration parameters in the C/C++ IDE installation page (if desired) and select **INSTALL**.

* * *

### **Install Coin 3D**

Coin and SoXt are requirements for building and running the Rehearsal Player on a Linux platform. Instructions for building these dependencies can be found at

* Coin v4.0: [Coin3D 4.0.0 Build Instructions for Linux](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Linux)
* SoXt v1.4.0 [SoXt 1.4.0 Build Environment ](https://github.com/magic-lantern-studio/soxt/wiki/SoXt-1.4.0-Build-Environment)

##### Deprecated

* Coin v3.1.3: [Coin3D Build Instructions For Linux](https://github.com/magic-lantern-studio/mle-coin3d/wiki/Coin3D-3.1.3-Build-Instructions-for-Linux)
* SoXt v1.3.0: [SoXt Build Instructions](https://github.com/magic-lantern-studio/mle-SoXt/wiki/SoXt-Build-Environment)

* * *

### **Install FreeImage**

To install FreeImage, you can do the following:

~~~~~
$ sudo apt install libfreeimage-dev
~~~~~

If you want to build this library from source instead, then follow the instructions on the [FreeImage Build Instructions for Linux](https://github.com/magic-lantern-studio/freeimage/wiki/FreeImage-Build-Instructions-for-Linux) wiki page.

Note that on Linux, the FREEIMAGEDIR environment variable is not currently being used by the Magic Lantern build system.

Note that FreeImage v3.18.0 is required for Ubuntu 18.04 platform (earlier versions fail to build).

* * *

### **Install log4cxx**

The log4cxx library is used by the Digital Workprint library to log debug messages. To install the log4cxx library, use

~~~~~
$ sudo apt-get install liblog4cxx-dev
~~~~~

* * *

### **Add SSH key to Github Account**

The Magic Lantern repositories on Github are configured to use SSH. In order to retrieve the source, you will need to generate an SSH key and install the key in your Github user account. Instructions for doing this step may be found at [Adding a new SSH key to your Github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account)

Note that in order to avoid entering your passphrase each time you access a repository, you will want to add the key to your ssh-agent. Instructions for doing this may be found at [Generating a new SSH key and adding it to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

* * *

### **Retrieve the Source**

Using the Google 'repo' command, retrieve the Magic Lantern source:

~~~~~
$ mkdir Github-MagicLantern
$ cd Github-MagicLantern
$ repo init -u git@github.com:magic-lantern-studio/mle-manifests
$ repo sync
~~~~~

After the source code has been retrieved, it is necessary to stage the $MLE_HOME directory. To do this, links will be created from the MLE_HOME directory to the downloaded source located in _Github-MagicLantern_. Run the following script in the Github-MagicLantern directory:

~~~~~
$ ./mle-core-env/bin/scripts/stagemle.sh 
~~~~~

* * *

### **Build the Core _util_ Library for Tools**

These instructions build the Core util libraries for the Magic Lantern Studio tools using the Eclipse IDE.

  * Eclipse Project: _"$MLE_HOME/Core/util/linux/build/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlutil* project.

In the Eclipse *ProjectExplorer*, right-click on the **libmlutil** project and select **"Build Project"** from the pop-up menu.

> [!NOTE]
> Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/Core/util/linux/build"*) and then run **"make distclean"**).
>
> **"make maintainer-clean"** will clobber just about everything that is auto-generated.

To install the library, right-click on the **libmlutil** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlutil.a**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug)
_**libmlutil.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _util_

Use the following instructions to build the libmlutil libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libmlutil_install

> [!NOTE]
> Use "make libmlutil_clean" to remove all build artifacts.

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Core _math_ Libraries**

These instructions build the Core math libraries for the Magic Lantern Studio tools, the Magic Lantern SDK for the OpenGL target, and the Magic Lantern Rehearsal Player. The Eclipse IDE development tool is used.

  * Eclipse Project: _"$MLE_HOME/Core/math/linux/libmlmath/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlmath* project.

In the Eclipse *ProjectExplorer*, right-click on the **libmlmath** project and select **"Build Project"** from the pop-up menu.

> [!NOTE]
> Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/Core/math/linux/libmlmath"*) and then run **"make distclean"**).

To install the library, right-click on the **libmlmath** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern SDK (OpenGL Target Platform) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlmath.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) 
_**libmlmath.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
  
where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _math_

Use the following instructions to build the libmlmath libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libmlmath_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Digital Workprint Libraries**

These instructions build the Digital Workprint libraries for the Magic Lantern Studio tools and Rehearsal Player using the Eclipse IDE.

  * Eclipse Project: _"$MLE_HOME/DigitalWorkprint/lib/linux/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libDWP* project.

In the Eclipse *ProjectExplorer*, right-click on the **libDWP** project and select **"Build Project"** from the pop-up menu.

> [!NOTE]
> Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/DigitalWorkprint/lib/linux"*) and then run **"make distclean"**).

To install the library, right-click on the **libDWP** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern SDK (OpenGL Target Platform) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libDWP.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) 
_**libDWP.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
  
where MLE_ROOT is currently _/opt/MagicLantern_.

The executable components that are built for the Magic Lantern SDK include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
DWPChecker.exe | _"$MLE_ROOT/bin"_ | DWP Validation tool, Magic Lantern Studio (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _DWP_

Use the following instructions to build the libDWP libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libDWP_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Digital Playprint Libraries**

These instructions build the Digital Playprint libraries for the Magic Lantern Studio tools using the Eclipse IDE.

  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/lib/linux/.project"_
 
Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libDPP* project.

In the Eclipse *ProjectExplorer*, right-click on the **libDPP** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libDPP** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libDPP.a**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
_**libDPP.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug)

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _DPP_

Use the following instructions to build the libDPP libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libDPP_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Digital Playprint Runtime Library for Tools**

These instructions explain how to build the Digital Playprint runtime component employed by the Magic Lantern Studio mastering tools using the Eclipse IDE.

  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/runtime/linux/.project"_
 
Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libplayprint* project.

In the Eclipse *ProjectExplorer*, right-click on the **libplayprint** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libplayprint** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libplayprint.a**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
_**libplayprint.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug)

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _playprint_

Use the following instructions to build the libplayprint libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libplayprint_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Mastering Library and Tools**

These instructions explain how to build the Digital Playprint library employed by the Magic Lantern Studio mastering tools. It also explains how to build the mastering tools.

  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/libDPPGen/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/gentables/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/gengroup/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/genscene/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/genmedia/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/genmakefile/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/genppscript/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/gendpp/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/dumpgroup/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/dumpscene/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/dumpmedia/.project"_
  * Eclipse Project: _"$MLE_HOME/DigitalPlayprint/master/linux/dumpdpp/.project"_
 
Import the above Eclipse projects by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above Eclipse project.

In the Eclipse *ProjectExplorer*, right-click on the Eclipse project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the Eclipse project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libDPPGen.a**_ | _"$MLE_ROOT\lib"_ | Magic Lantern Studio Mastering Library (Debug) 
_**libDPPGend.so**_ | _"$MLE_ROOT\lib\"_ | Magic Lantern Studio Mastering Library (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

The executable tools that are built include 

Exectuable | Directory Location | Component
---------- | ------------------ | ---------
_**gentables.exe**_ | _"$MLE_ROOT\bin"_ | Generates the tables (source code) for the title (Debug) 
_**gengroup.exe**_ | _"$MLE_ROOT\bin"_ | Generates the Group chunks for the DPP (Debug) 
_**genscene.exe**_ | _"$MLE_ROOT\bin"_ | Generates the Scene chunks for the DPP (Debug) 
_**genmedia.exe**_ | _"$MLE_ROOT\bin"_ | Generates the MediaRef chunks for the DPP (Debug) 
_**gendppscript.exe**_ | _"$MLE_ROOT\bin"_ | Generates a TCL script for laying out the DPP (Debug) 
_**gendpp.exe**_ | _"$MLE_ROOT\bin"_ | Generates a DPP using the TCL script (Debug) 
_**genmakefile.exe**_ | _"$MLE_ROOT\bin"_ | Generates a Makefile for the title (Debug)
_**dumpgroup.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a Group chunk (Debug) 
_**dumpmedia.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a MediaRef chunk (Debug) 
_**dumpscene.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a Scene chunk (Debug) 
_**dumpdpp.exe**_ | _"$MLE_ROOT\bin"_ | Dump the contents of a Digital Playprint (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _mastering_

Use the following instructions to build the mastering libraries and tools in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libDPPGen_install
3. make gentables_install
4. make gengroup_install
5. make genscene_install
6. make genmedia_install
7. make genmakefile_install
7. make genppscript_install
8. make gendpp_install
9. make dumpgroup_install
10. make dumpscene_install
11. make dumpmedia_install
12. make dumpdpp_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern Runtime Engine Libraries**

These instructions build the Magic Lantern SDK Runtime Engine libraries for the Inventor and OpenGL platforms using the Eclipse IDE. 

  * Eclipse Makefile: _"$MLE_HOME/Core/mlert/linux/rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Core/mlert/linux/runtime/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Core/mlert/linux/inventor/.project"_
 
Import the above Eclipse projects by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlert* projects.

Build for the Inventor targets. The Rehearsal Player is an Inventor target utilizing the Coin3D implementation for Inventor. In the Eclipse *ProjectExplorer*, right-click on the **libmlert-rehearsal** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlert-rehearsal** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

Build for the OpenGL target. In the Eclipse *ProjectExplorer*, right-click on the **libmlert-runtime** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlert-runtime** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlert.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern SDK (Debug) 
_**libmlert.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern SDK (Debug)
_**libmlert.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern SDK (Debug) 
_**libmlert.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern SDK (Debug)
_**libmlert.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern SDK (Debug) 
_**libmlert.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern SDK (Debug)

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _Runtime Engine_

Use the following instructions to build the runtime engine libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libmlert_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### Build the Magic Lantern Loader Libraries

These instructions build the Magic Lantern SDK loader libraries for the Rehearsal, Runtime and Inventor platforms using the Eclipse IDE. 

  * Eclipse Makefile: _"$MLE_HOME/Parts/loaders/build/rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/loaders/build/runtime/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/loaders/build/inventor/.project"_
 
Import the above Eclipse projects by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlloaders* projects.

#### Build the libmlloaders_rehearsal Project

Build for the Rehearsal targets. The Rehearsal Player is an Inventor target utilizing the Coin3D implementation for Inventor. In the Eclipse *ProjectExplorer*, right-click on the **libmlloaders-rehearsal** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlloaders-rehearsal** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built include

| Library | Directory Location | Component |
| ------- | ------------------ | --------- |
| libmlloaders.a | "$MLE_ROOT/lib/mle/rehearsal" | Magic Lantern Studio Loaders (Debug) |
| libmlloaders.so | "$MLE_ROOT/lib/mle/rehearsal" | Magic Lantern Studio Loaders (Debug) |

where **MLE_ROOT** is currently _/opt/MagicLantern_.

#### Build the libmlloaders-runtime Project

Build for the Runtime targets. In the Eclipse *ProjectExplorer*, right-click on the **libmlloaders-runtime** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlloaders-runtime** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built include

| Library | Directory Location | Component |
| ------- | ------------------ | --------- |
| libmlloaders.a | "$MLE_ROOT/lib/mle/runtime" | Magic Lantern Studio Loaders (Debug) |
| libmlloaders.so | "$MLE_ROOT/lib/mle/runtime" | Magic Lantern Studio Loaders (Debug) |

where **MLE_ROOT** is currently _/opt/MagicLantern_.

#### Build the libmlloaders-inventor Project

Build for the Runtime targets. In the Eclipse *ProjectExplorer*, right-click on the **libmlloaders-inventor** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlloaders-inventor** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built include

| Library | Directory Location | Component |
| ------- | ------------------ | --------- |
| libmlloaders.a | "$MLE_ROOT/lib/mle/inventor" | Magic Lantern Studio Loaders (Debug) |
| libmlloaders.so | "$MLE_ROOT/lib/mle/inventor" | Magic Lantern Studio Loaders (Debug) |

where **MLE_ROOT** is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _Loaders_

Use the following instructions to build the loader libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libmlloaders_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern SDK Properties Distribution**

These instructions discuss how to build the Properties and Digital Workprints for Magic Lantern SDK. The Eclipse project is

  * Eclipse Makefile: _"$MLE_HOME/Parts/props/linux/.project"_

#### **Build the props Project**

Import the above Eclipse _props_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **props** project and select **"Build Project"** from the pop-up menu.

This distributes the props header files to _"$MLE_ROOT/include/mle"_ and the props workprint files to _"$MLE_ROOT/include/workprints"_.
There are no props related libraries.

> Note: the Wizzer Works ISM (Independent Software Module) scripts are no longer used to install the property artifacts.

#### Batch Build Instructions for _properties_

Use the following instructions to build the properties libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make props_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern SDK Roles**

These instructions build the Magic Lantern Roles for the Inventor platform. There are three targets for the Inventor components:

  * Eclipse Makefile: _"$MLE_HOME/Parts/roles/inventor/build/linux/ivrole-rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/roles/inventor/build/linux/ivrole-inventor/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/roles/inventor/build/linux/ivrole-runtime/.project"_

#### **Build the ivrole-rehearsal Project**

Import the above Eclipse _ivrole-rehearsal_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivrole-rehearsal** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libivroles.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio SDK (Debug) 
_**libivroles.so**_ |  _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio SDK (Debug) 
_**MleIv2dRole.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio 2D Role for Inventor target (Debug) 
_**MleIv2dRole.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio 2D Role for Inventor target (Debug) 
_**MleIv3dRole.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio 3D Role for Inventor target (Debug) 
_**MleIv3dRole.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio 3D Role for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivrole-inventor Project**

Import the above Eclipse _ivrole-inventor_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivrole-inventor** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libivroles.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio SDK (Debug) 
_**libivroles.so**_ |  _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio SDK (Debug) 
_**MleIv2dRole.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio 2D Role for Inventor target (Debug) 
_**MleIv2dRole.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio 2D Role for Inventor target (Debug) 
_**MleIv3dRole.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio 3D Role for Inventor target (Debug) 
_**MleIv3dRole.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio 3D Role for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivrole-runtime Project**

Import the above Eclipse _ivrole-runtime_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivrole-runtime** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libivroles.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio SDK (Debug) 
_**libivroles.so**_ |  _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio SDK (Debug) 
_**MleIv2dRole.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio 2D Role for Inventor target (Debug) 
_**MleIv2dRole.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio 2D Role for Inventor target (Debug) 
_**MleIv3dRole.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio 3D Role for Inventor target (Debug) 
_**MleIv3dRole.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio 3D Role for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _roles_

Use the following instructions to build the roles libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make roles_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern SDK Sets**

These instructions build the Magic Lantern Sets for the Inventor platform. There are three targets for the Inventor targer:

  * Eclipse Makefile: _"$MLE_HOME/Parts/sets/inventor/build/ivset-rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/sets/inventor/build/ivset-inventor/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/sets/inventor/build/ivset-runtime/.project"_

#### **Build the ivset-rehearsal Project**

Import the above Eclipse _ivset-rehearsal_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivset-rehearsal** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvSet.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio Set for Inventor target (Debug) 
_**MleIvSet.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio Set for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivset-inventor Project**

Import the above Eclipse _ivset-inventor_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivset-inventor** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvSet.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio Set for Inventor target (Debug) 
_**MleIvSet.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Magic Lantern Studio Set for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivset-runtime Project**

Import the above Eclipse _ivset-runtime_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivset-runtime** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvSet.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio Set for Inventor target (Debug) 
_**MleIvSet.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Magic Lantern Studio Set for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _sets_

Use the following instructions to build the sets libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make sets_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern SDK MediaRefs**

These instructions build the Magic Lantern MediaRefs for the Inventor platform. There are three targets for the Inventor components:

  * Eclipse Makefile: _"$MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-runtime/.project"_

#### **Build the ivmref-rehearsal Project**

Import the above Eclipse _ivmref-rehearsal_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivmref-rehearsal** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle3dModelMediaref.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Model MediaRef for Inventor target (Debug) 
_**Mle3dModelMediaref.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Model MediaRef for Inventor target (Debug) 
_**Mle3dTextureMapMediaref.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Texture Map MediaRef for Inventor target (Debug) 
_**Mle3dTextureMapMediaref.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Texture Map MediaRef for Inventor target (Debug) 
_**Mle3dColorMapMediaref.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Color Map MediaRef for Inventor target (Debug) 
_**Mle3dColorMapMediaref.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Color Map MediaRef for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivmref-inventor Project**

Import the above Eclipse _ivmref-inventor_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivmref-inventor** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle3dModelMediaref.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Model MediaRef for Inventor target (Debug) 
_**Mle3dModelMediaref.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Model MediaRef for Inventor target (Debug) 
_**Mle3dTextureMapMediaref.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Texture Map MediaRef for Inventor target (Debug) 
_**Mle3dTextureMapMediaref.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Texture Map MediaRef for Inventor target (Debug) 
_**Mle3dColorMapMediaref.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Color Map MediaRef for Inventor target (Debug) 
_**Mle3dColorMapMediaref.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Color Map MediaRef for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivmref-runtime Project**

Import the above Eclipse _ivmref-runtime_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivmref-runtime** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle3dModelMediaref.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Model MediaRef for Inventor target (Debug) 
_**Mle3dModelMediaref.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Model MediaRef for Inventor target (Debug) 
_**Mle3dTextureMapMediaref.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Texture Map MediaRef for Inventor target (Debug) 
_**Mle3dTextureMapMediaref.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Texture Map MediaRef for Inventor target (Debug) 
_**Mle3dColorMapMediaref.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Color Map MediaRef for Inventor target (Debug) 
_**Mle3dColorMapMediaref.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Color Map MediaRef for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _mediarefs_

Use the following instructions to build the mediarefs libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make mediarefs_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern SDK Stages**

These instructions build the Magic Lantern Stages for the Inventor platform. There are three targets for the Inventor components:

  * Eclipse Makefile: _"$MLE_HOME/Parts/stages/inventor/build/linux/ivstage-rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/stages/inventor/build/linux/ivstage-inventor/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/stages/inventor/build/linux/ivstage-runtime/.project"_

#### **Build the ivstage-rehearsal Project**

Import the above Eclipse _ivstage-rehearsal_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivstage-rehearsal** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvtage.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Stage for Inventor target (Debug) 
_**MleIvStage.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Stage for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivstage-inventor Project**

Import the above Eclipse _ivstage-inventor_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivstage-inventor** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvtage.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Stage for Inventor target (Debug) 
_**MleIvStage.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Stage for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivstage-runtime Project**

Import the above Eclipse _ivstage-runtime_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivstage-runtime** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvtage.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Stage for Inventor target (Debug) 
_**MleIvStage.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Stage for Inventor target (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _stages_

Use the following instructions to build the stages libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make stages_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern SDK Actors**

These instructions build the Magic Lantern Actors for the Inventor platform. There are three targets for the Inventor components:

  * Eclipse Makefile: _"$MLE_HOME/Parts/actors/inventor/build/linux/ivactor-rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/actors/inventor/build/linux/ivactor-inventor/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Parts/actors/inventor/build/linux/ivactor-runtime/.project"_

#### **Build the ivactor-rehearsal Project**

Import the above Eclipse _ivactor-rehearsal_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivactor-rehearsal** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleEscapeActor.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Escape Key Actor (Debug) 
_**MleEscapeActor.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Escape Key Actor (Debug) 
_**Mle3dCameraActor.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Camera Actor (Debug) 
_**Mle3dCameraActor.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | 3D Camera Actor (Debug) 
_**Mle2dImageActor.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Image Actor(Debug) 
_**Mle2dImageActor.so**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Image Actor (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivactor-inventor Project**

Import the above Eclipse _ivactor-inventor_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivactor-inventor** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleEscapeActor.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Escape Key Actor (Debug) 
_**MleEscapeActor.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Escape Key Actor (Debug) 
_**Mle3dCameraActor.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Camera Actor (Debug) 
_**Mle3dCameraActor.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | 3D Camera Actor (Debug) 
_**Mle2dImageActor.a**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Image Actor(Debug) 
_**Mle2dImageActor.so**_ | _"$MLE_ROOT/lib/mle/inventor"_ | Image Actor (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### **Build the ivactor-runtime Project**

Import the above Eclipse _ivactor-runtime_ project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *linux* project.

In the Eclipse *ProjectExplorer*, right-click on the **ivactor-runtime** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleEscapeActor.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Escape Key Actor (Debug) 
_**MleEscapeActor.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Escape Key Actor (Debug) 
_**Mle3dCameraActor.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Camera Actor (Debug) 
_**Mle3dCameraActor.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | 3D Camera Actor (Debug) 
_**Mle2dImageActor.a**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Image Actor(Debug) 
_**Mle2dImageActor.so**_ | _"$MLE_ROOT/lib/mle/runtime"_ | Image Actor (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _actors_

Use the following instructions to build the actors libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make actors_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### **Build the Magic Lantern Authoring Toolkit**

These instructions build the Magic Lantern Studio Authoring Toolkit, ATK, for the Inventor platform. 

  * Eclipse Makefile: _"$MLE_HOME/ATK/linux/rehearsal/.project"_
 
Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *rehearsal* project.

In the Eclipse *ProjectExplorer*, right-click on the **libmleatk** project and select **"Build Project"** from the pop-up menu.
  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmleatk.a**_ | _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio ATK (Debug) 
_**libmleatk.so**_ |  _"$MLE_ROOT/lib/mle/rehearsal"_ | Magic Lantern Studio ATK (Debug) 

where MLE_ROOT is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _ATK_

Use the following instructions to build the ATK libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libmleatk_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

### Build the Magic Lantern Loader Libraries

These instructions build the Magic Lantern SDK loader libraries for the Rehearsal, Runtime and Inventor platforms using the Eclipse IDE. 

  * Eclipse Makefile: _"$MLE_HOME/Loaders/rehearsal/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Loaders/runtime/.project"_
  * Eclipse Makefile: _"$MLE_HOME/Loaders/inventor/.project"_
 
Import the above Eclipse projects by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlloaders* projects.

#### Build the libmlloaders_rehearsal Project

Build for the Rehearsal targets. The Rehearsal Player is an Inventor target utilizing the Coin3D implementation for Inventor. In the Eclipse *ProjectExplorer*, right-click on the **libmlloaders-rehearsal** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlloaders-rehearsal** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built include

| Library | Directory Location | Component |
| ------- | ------------------ | --------- |
| libmlloaders.a | "$MLE_ROOT/lib/mle/rehearsal" | Magic Lantern Studio Loaders (Debug) |
| libmlloaders.so | "$MLE_ROOT/lib/mle/rehearsal" | Magic Lantern Studio Loaders (Debug) |

where **MLE_ROOT** is currently _/opt/MagicLantern_.

#### Build the libmlloaders-runtime Project

Build for the Runtime targets. In the Eclipse *ProjectExplorer*, right-click on the **libmlloaders-runtime** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlloaders-runtime** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built include

| Library | Directory Location | Component |
| ------- | ------------------ | --------- |
| libmlloaders.a | "$MLE_ROOT/lib/mle/runtime" | Magic Lantern Studio Loaders (Debug) |
| libmlloaders.so | "$MLE_ROOT/lib/mle/runtime" | Magic Lantern Studio Loaders (Debug) |

where **MLE_ROOT** is currently _/opt/MagicLantern_.

#### Build the libmlloaders-inventor Project

Build for the Runtime targets. In the Eclipse *ProjectExplorer*, right-click on the **libmlloaders-inventor** project and select **"Build Project"** from the pop-up menu.

To install the library, right-click on the **libmlloaders-inventor** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built include

| Library | Directory Location | Component |
| ------- | ------------------ | --------- |
| libmlloaders.a | "$MLE_ROOT/lib/mle/inventor" | Magic Lantern Studio Loaders (Debug) |
| libmlloaders.so | "$MLE_ROOT/lib/mle/inventor" | Magic Lantern Studio Loaders (Debug) |

where **MLE_ROOT** is currently _/opt/MagicLantern_.

#### Batch Build Instructions for _Loaders_

Use the following instructions to build the loader libraries in batch mode (without Eclipse):

1. cd $MLE_HOME/build/linux
2. make libmlloaders_install

See [Linux Makefile Targets](https://github.com/magic-lantern-studio/mle-documentation/wiki/Linux-Makefile-Targets) for more information on available build targets.

* * *

## Unit Testing

Magic Lantern uses the Google Test framework to perform unit testing. For more information on setting up Google Test and executing test cases developed for Magic Lantern, please go to

[[Unit Testing for Linux Platform]]

* * *

## Rehearsal Player
The Magic Lantern Rehearsal Player is based on Open Inventor as implemented by the Coin3D and the SoXt libraries. The above instructions support the SDK for the Open Inventor target. More details for building the Rehearsal Player can be found at

[Rehearsal Player Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Rehearsal-Player-Build-Environment-for-Linux-Platform)

