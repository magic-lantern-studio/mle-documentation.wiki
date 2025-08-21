Welcome to the Magic Lantern Developer Wiki. This tool is used to provide documentation concerning the development tasks and methodologies for the Magic Lantern project. Here you can find reference to valuable information concerning Magic Lantern development tasks. 

## Table of Contents
* [Build Instructions](#build-instructions)
  * [Magic Lantern SDK Components](#magic-lantern-sdk-components)
  * [Magic Lantern Studio Components](#magic-lantern-studio-components)
    * [Rehearsal Player](#rehearsal-player)
      * [Dependencies](#dependencies)
      * [Build Instructions](#build-instructions-1)
    * [Mastering Tools](#mastering-tools)
    * [Magic Lantern Studio IDE](#magic-lantern-studio-ide)
      * [Magic Lantern Java2D Studio IDE Build Environment](#magic-lantern-java2d-studio-ide-build-environment)
      * [Magic Lantern Android Studio IDE Build Environment](#magic-lantern-android-studio-ide-build-environment)
* [Multiple Build Environments](#multiple-build-environments)
* [Windows Build Notes](#windows-build-notes-deprecated)
* [Testing Magic Lantern](#testing-magic-lantern)

## Build Instructions

The Magic Lantern components are currently developed using the C++ and Java programming languages. This section describes how to build the components for the various technologies targeted by the Magic Lantern SDK and tool chain. 

### **Magic Lantern SDK Components**

The Magic Lantern Software Development Kit is comprised of a Runtime Engine and components, or parts, that are used to construct the application title. These parts are called Actors, Roles, Sets, Stages and Mediarefs. 

An **Actor** is the basic unit of action and presentation within a title. A **Role** is the software module that handles the _actors_ platform-dependent presentation on a _set_. A **Set** is an abstract view of a collection of _actors_ that are presented on a _stage_. A _set_ is used to manage a presentation, such as a 3D scene-graph or 2D windowing environment. The **Stage** is a collection of services on the target platform, such as rendering, input, sound, physical modeling, proximity and collision detection, and event handling. The _stage_, _set_, and _role_ are the platform specific components in a Magic Lantern title. The _actor_ is a platform independent component in a Magic Lantern title. Finally, a **Mediaref** is an object used to reference the representation of media across multiple platforms. It is currently a pointer to an outside media file, such as a graphics image or an audio file. 

The Magic Lantern SDK is currently available as native C++ libraries as well as Java JAR packages. The C++ code base can be built using Microsoft Visual Studio 2022 for Windows 11 platforms. The GNU g++ and autoconf development environments are used to build the C++ libraries for Linux platforms. The Java JAR packages are currently built using the Eclipse development environment. An Android solution has also been developed and can be built using Android Studio.

The following links can be used to build the supported targets:

  * [[SDK Build Environment using Microsoft Visual Studio]]
  * [[SDK Build Environment using Microsoft MSBuild]]
  * [[SDK Build Environment for Linux Platform]]
  * [[SDK Build Environment for Qt Linux Platform]]
  * [[SDK Build Environment for J2SE Platform]]
  * [SDK Build Environment for Android Platform](https://github.com/magic-lantern-android-studio/mle-documentation/wiki/SDK-Build-Environment-for-Android-Platform)


* * *

### **Magic Lantern Studio Components**

The Magic Lantern Studio is the collection of tools used to help build and deploy Magic Lantern titles. It is comprised of authoring tools used in the construction and rehearsing of the title. The Magic Lantern Studio also provides tools to facilitate mastering to specific device targets (i.e. Java2D, Android, J2ME). 

The Magic Lantern Studio is comprised of the following tools: 

  * Rehearsal Player 
  * Mastering Tools 
  * Magic Lantern Studio IDE 

#### **Rehearsal Player**

The Magic Lantern Rehearsal Player is a tool used to rehearse a Digital Workprint. The user can exercise a Magic Lantern title using the Rehearsal Player without mastering the title to a specific target. The player currently runs on the Microsoft Windows 11 and Ubuntu 22.04 LTS Linux platforms. 

##### **Dependencies**

The Rehearsal Player has the following dependencies: 

  1. Coin library, version 4.0.0. You can download the library from [coin](https://github.com/magic-lantern-studio/coin). 
  2. SoWin library, version 1.5.0. You can download the library from [SoWin](https://github.com/magic-lantern-studio/sowin). 
  3. simage library, version 1.8.0. You can download the library from [simage](https://github.com/magic-lantern-studio/simage). 
  4. FreeImage, version 3.18.0. You can download the library from [FreeImage](http://freeimage.sourceforge.net/) or build it from the Magic Lantern project, [freeimage](https://github.com/magic-lantern-studio/freeimage). 
  5. Microsoft Visual Studio 2022.

>[!Note]
> Project workspaces are available for Microsoft Visual Studio 2017, 2010, 2005 and Visual Studio 6; however,
> Wizzer Works no longer supports these tool chain.

##### **Build Instructions**

The Rehearsal Player is built upon Silicon Graphics [Open Inventor](http://en.wikipedia.org/wiki/Open_Inventor) technology. It currently uses the [Coin](https://github.com/coin3d/coin) library, an independent implementation of the API. Wizzer Works has made some minor modifications to the Coin implementation to facilitate new UI components, _SoTransformer2Dragger_ and _SoTransformer2Manip_. A patch identifying these modifications for version 4.0.0 of the Coin library will soon be available. For now, the modifications can be tracked here: 

  * [Coin 4.0.0 Modifications](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Modifications)
  * [[Building Coin]]

The Rehearsal Player can be built for the Microsoft Windows 7 platforms using the following environment: 

  * [[Rehearsal Player Build Environment using Microsoft Visual Studio]]

#### **Mastering Tools**

The Magic Lantern mastering tools are used to generate a Digital Playprint and code for the target platform. These tools include:

  * **gentables** - generate the Title runtime tables
  * **gengroup** - generate the Title Actor Groups
  * **genscene** - generate the Title Scenes
  * **genmedia** - generate the Title Media References
  * **genppscript** - generate the Digital Playprint build script
  * **gendpp** - generate the Digital Playprint
  * **genmakefile** - generate the Title Makefile
  * **dumpgroup** - Dump the contents of the Actor Group Chunks
  * **dumpscene** - Dump the contents of the Scene Chunks
  * **dumpmedia** - Dump the contents of the Media Reference Chunks
  * **dumpdpp** - Dump the contents of the Digital Playprint

#### **Magic Lantern Studio IDE**

The Magic Lantern Studio IDE is an integrated development environment used to develop, test and debug Magic Lantern titles. The IDE is built upon the Eclipse open source platform and is comprised of a collection of plug-ins and tools that have been compiled for the Microsoft Windows platform. 

The Magic Lantern plug-ins for Eclipse are packaged together so that they address the needs for particular Magic Lantern targets. For example, some of the plug-ins target Java SE and Java2D titles, while other plug-ins are designed for building Android applications. The following Magic Lantern IDE configurations are under development: 

  * Magic Lantern Java2D Studio IDE 
  * Magic Lantern Android Studio IDE 
  * Magic Lantern DirectX Studio IDE (TBD)
  * Magic Lantern BRender IDE (OBSOLETE) 

##### **Magic Lantern Java2D Studio IDE Build Environment**

The Java2D Studio IDE is used to build Magic Lantern titles targeting the Java SE and Java2D platform. 

To build this tool chain, please follow these instructions: [[IDE Build Environment for Java2D Studio]]. 

To build the Magic Lantern Java2D Studio distribution package, first follow the above instructions for the **IDE Build Environment for Java2D Studio**. Then create the product using the following instructions: [[Java2D Studio Product Build Instructions]]. 

##### **Magic Lantern Android Studio IDE Build Environment**

The Android Studio IDE is currently used to build Magic Lantern titles targeting the Google Android platform. 

Earlier efforts were based on the Eclipse IDE (also called Android Studio). To build this tool chain, please follow these instructions: [[IDE Build Environment for Android Studio]]. 

##### **Magic Lantern DirectX Studio IDE Build Environment**

TBD - A work-in-progress.

* * *

## **Multiple Build Environments**

It is possible to use multiple build environments in parallel (i.e. Linux autoconf build env and Linux Qt Studio build env). To do this, setup separate MLE_HOME directories and switch between them using a shell function.

>[!Note]
> These environment variables need to also be configured in the respective IDEs (e.g. Eclipse, Qt Studio)

### Linux autoconf Environment

The following is a bash shell function for setting up an Eclipse autoconf build environment.

````
function mlestudioenv () {
    echo "Setting Magic Lantern Studio Environment"
    echo "    Use Eclipse IDE and autoconf build environment,"
    echo ""

    export MLE_HOME=/media/workarea/msm/Projects/WizzerWorks/MagicLanternStudioHome
    export MLE_ROOT=/opt/MagicLantern
    export MLE_WORKPRINTS=$MLE_ROOT/include/workprints
    unset QT_CC

    echo "    MLE_HOME = $MLE_HOME"
    echo "    MLE_ROOT = $MLE_ROOT"
    echo "    MLE_WORKPRINTS = $MLE_WORKPRINTS"

    cd $MLE_HOME
}
````

### Linux Qt Studio Environment

The following is a bash shell function for setting up a Qt Studio build environment.

````
function mleqtenv () {
    echo "Setting Magic Lantern Python Environment"
    echo "    Use Qt Studio and qmake build environment."
    echo ""

    export MLE_HOME=/media/workarea/msm/Projects/WizzerWorks/MagicLanternQtHome
    export MLE_ROOT=/opt/MagicLantern
    export MLE_WORKPRINTS=$MLE_ROOT/include/workprints
    export QT_CC=Qt_5_12_11_GCC

    echo "    MLE_HOME = $MLE_HOME"
    echo "    MLE_ROOT = $MLE_ROOT"
    echo "    MLE_WORKPRINTS = $MLE_WORKPRINTS"
    echo "    QT_CC = $QT_CC"

    cd $MLE_HOME
}
````
* * *

## **Windows Build Notes** [Deprecated]

>[!Note]
> Visual Studio 2022 is the current, supported Windows build environment.

  * [[Microsoft Visual Studio 2005 Notes]]
  * **Turn off the Microsoft UAC**. These build instructions are based on using mapped network drives ("M:") in Microsoft Windows. If you are building on the Vista and Windows 7 platforms, you will probably run into issues with the post-build events that copy the header files and binaries to $MLE_HOME. You will most-likely see errors about an "Invalid drive specification". This is the Windows UAC (User Account Control) getting in the way (for more information, see this [article](http://blogs.msdn.com/b/cjacks/archive/2007/02/19/mapped-network-drives-with-uac-on-windows-vista.aspx)). 
  * **Create a MSBuild .proj file**. To create a Microsoft build project (MSBuild) from a Microsoft Solution file (**.sln**), use the following directions. If the solution builds successfully, an addition MSBuild **.proj** file is created (this is the file that MSBuild creates internally to process .sln files). 
    * cd directory location of Solution file 
    * set MSBuildEmitSolution=1 
    * msbuild &lt;your project&gt;&gt;.sln 
  * **Turn off parallel builds**. Visual Studio will attempt to build projects in parallel if you hav a multi-processor computer. This may cause problems with temporary locked files. Turning off parallel builds seems to fix most things. Go to _Tools-&gt;Options-&gt;Project and Solutions-&gt;Build and Run_. Then set maximum number of parallel project builds to 1. 

* * *

## Testing Magic Lantern

This section discusses how to test the various Magic Lantern technologies. 

To test the Magic Lantern SDK, several titles have been developed to exercise the Java and C++ APIs. 

### Testing the Java2D Target

The following titles may be used to test the Magic Lantern Java2D Target: 

  * [[HelloWorld Title for Java2D]]
  * [[DPP Image Test Title for Java2D]]

### Testing the BRender Target

The following titles may be used to test the Magic Lantern BRender Target: 

  * [Moving Teapot Title for BRender](https://github.com/magic-lantern-studio/mle-titles/wiki/Moving-Teapot-Title-for-BRender-Platform)

### Testing the Rehearsal Player

The following titles may be used to test the Magic Lantern Rehearsal Player: 

  * [Null Title for Rehearsal Player](https://github.com/magic-lantern-studio/mle-titles/wiki/Null-Title-for-Rehearsal-Player)
  * [Moving Teapot Title for Rehearsal Player](https://github.com/magic-lantern-studio/mle-titles/wiki/Moving-Teapot-Title-for-Rehearsal-Player)