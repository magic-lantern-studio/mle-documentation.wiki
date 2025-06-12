This page discusses how to build the Magic Lantern SDK for Microsoft 32-bit and 64-bit platforms using Visual Studio. Instructions for building the Magic Lantern SDK for Microsoft platforms using MSBuild can be found at [[SDK Build Environment using Microsoft MSBuild]].

>[!Note]
> The current project directories are usually located under a _win32_ directory, even though the Visual Studio solutions and projects are configured for both 32-bit and 64-bit architectures.
>
> This project configuration will soon change since Magic Lantern will not be supporting 32-bit components in the near future.

## Table of Contents
* [Dependencies](#dependencies)
* [Assumptions](#assumptions)
* [Environment Variables](#environment-variables)
* [Details](#details)
  * [Download Source](#download-source)
    * [Stage the Build Environment](#stage-the-build-environment)
  * [Build the Core util Library for Tools](#build-the-core-util-library-for-tools)
  * [Build the Core math Libraries](#build-the-core-math-libraries)
  * [Build the Digital Workprint Libraries](#build-the-digital-workprint-libraries)
  * [Build the Digital Playprint Libraries](#build-the-digital-playprint-libraries)
  * [Build the Digital Playprint Runtime Library for Tools](#build-the-digital-playprint-runtime-library-for-tools)
  * [Build the Mastering Library and Tools](#build-the-mastering-library-and-tools)
  * [Build the Magic Lantern Runtime Engine Libraries](#build-the-magic-lantern-runtime-engine-libraries)
  * [Build the Magic Lantern Loader Libraries](#build-the-magic-lantern-loader-libraries)
  * [Build the Magic Lantern SDK Properties Distribution](#build-the-magic-lantern-sdk-properties-distribution)
  * [Rehearsal Player Dependency Workaround](#rehearsal-player-dependency-workaround)
  * [Build the Magic Lantern SDK Mediarefs](#build-the-magic-lantern-sdk-mediarefs)
  * [Build the Magic Lantern SDK Roles](#build-the-magic-lantern-sdk-roles)
  * [Build the Magic Lantern SDK Sets](#build-the-magic-lantern-sdk-sets)
  * [Build the Magic Lantern SDK Behavior Packages](#build-the-magic-lantern-sdk-behavior-packages)
  * [Build the Magic Lantern SDK Actors](#build-the-magic-lantern-sdk-actors)
  * [Build the Magic Lantern Authoring Toolkit](#build-the-magic-lantern-authoring-toolkit)
  * [Build the Magic Lantern SDK Stages](#build-the-magic-lantern-sdk-stages)
  * [Build the Magic Lantern Rehearsal Player](#build-the-magic-lantern-rehearsal-player)

## Dependencies

This section identifies dependencies for building the Magic Lantern SDK. 

1. Version 3.10.11 of **Python** is installed.
   * Instructions assume that the installation directory is the default location chosen by the installer. The **PYTHON_HOME** environment variable will need to be set to indicate this location. 
   * Python is required by the mastering process to create a Digital Playprint. 
   * Instructions can be found at [Python-Development-Environment](https://github.com/magic-lantern-python-studio/mle-documentation/wiki/Python-Development-Environment#windows-platform) for Windows platform. 
2. **Microsoft Visual Studio 2022** is installed. Note that the following VS IDEs are no longer being supported:
    * Microsoft Visual Studio C++ v6.0 (deprecated)
    * Microsoft Visual Studio C++ 2005 (deprecated)
    * Microsoft Visual Studio C++ 2010 (deprecated)
    * Microsoft Visual Studio C++ 2017 (deprecated)
3. Version 4.0.0 of **Coin** is built and installed. 
   * Instructions assume that the installation directory is _M:\Coin3D_. The **COINDIR** environment variable will need to be set to indicate this location.
   * Coin is an implementation of the SGI Inventor framework. It is required by the Magic Lantern Rehearsal Player. 
   * The most recent version can be found at https://github.com/magic-lantern-studio/coin . 
   * Instructions to build the source can be found at https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows. 
4. Version 1.6.0 of **SoWin** is built and installed. 
   * Instructions assume that the installation directory is _M:\Coin3D_. 
   * The most recent version can be found at https://github.com/magic-lantern-studio/sowin . 
   * Instructions to build the source can be found at https://github.com/magic-lantern-studio/mle-documentation/wiki/SoWin-Build-Instructions-for-Windows. 
5. Version 3.18.0 of **FreeImage**
   * Instructions assume that the installation directory is _M:\FreeImage_. The **FREEIMAGEDIR** environment variable will need to be set to indicate this location.
   * The most recent version can be found at https://github.com/magic-lantern-studio/freeimage.
   * Magic Lantern build instructions are documented on [FreeImage Build Instructions](https://github.com/magic-lantern-studio/freeimage/wiki/FreeImage-Build-Instructions-for-Windows).

## Assumptions

These instructions assume the following 

  * The dependencies above are installed under a Windows drive labeled _"M"_ (e.g. M:). You can use the Microsoft Command, **subst**, to point "M:" to a file directory that will be the root of the Magic Lantern build environment. For example, _"subst M: F:/"_ will cause M: to reference the F drive. Or, _"subst M: C:\Users\msm"_ will cause M: to reference the "Users\msm" directory on the C drive.

>[!Note]
> Use "subst M: /D to unmap the drive.

  * The Magic Lantern software has been downloaded into the _"M:\Projects\MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"M:\Projects\MagicLantern"_. 
  * You already know how to use Microsoft Visual Studio 2022 (Microsoft Visual Studio C++ v6.0, 2005, 2010 and 2017 are not longer supported). 

## Environment Variables

### **_MLE_HOME_ Environment Variable**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"M:\Projects\MagicLantern"_. 

### **_MLE_ROOT_ Environment Variable**

Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"M:/Projects/MagicLantern"_. 

>[!Note]
> This variable uses the UNIX-style path delimiter ('/'). 

### **_MLE_WORKPRINTS_ Environment Variable**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _//M/Projects/MagicLantern_. 

The Magic Lantern Studio assumes that the Digital Workprints will be located under the _$MLE_WORKPRINTS/workprints_ directory. 

>[!Note]
> This variable uses a canonical path style for the drive (i.e. //M/). 

### **_MLEDEV_CORE_ Environment Variable**

Set the **MLEDEV_CORE** variable to the development directory where the Core library source is. This value will most likely be _$MLE_HOME\Core_. 

### **_MLEDEV_DWP_ Environment Variable**

Set the **MLEDEV_DWP** variable to the development directory where the Digital Workprint library source is. This value will most likely be _$MLE_HOME\DigitalWorkprint_. 

### **_MLEDEV_DPP_ Environment Variable**

Set the **MLEDEV_DPP** variable to the development directory where the Digital Playprint library source is. This value will most likely be _$MLE_HOME\DigitalPlayprint_. 

### **_PYTHON_HOME_ Environment Variable**

Set the **PYTHON_HOME** variable to the installation directory for _Python_. For these instructions, use _M:\Python_. 

### **_COINDIR_ Environment Variable**

Set the **COINDIR** variable to the installation directory for _Coin3D_. For these instructions, use _M:\Coin3D_. 

### **_FREEIMAGEDIR_ Environment Variable**

Set the **FREEIMAGEDIR** variable to the installation directory for _FreeImage_. For these instructions, use _M:\FreeImage\Dist_. 

### **_BRENDER_PATH_ Environment Variable**

>[!Note]
> The _BRender_ platform has been deprecated.

Set the **BRENDER_PATH** variable to the installation directory for _BRender_. For these instructions, use _M:\BRENDER\V1_2_1\DAT_. 

Note that the BRender target is **Obsolete** and only available on a 32-bit platform.

### **_PATH_ Environment Variable**

Make sure the following paths are part of the **PATH** environment variable. 

  * _M:\Projects\MagicLantern\bin_
  * _M:\Projects\MagicLantern\bin\rehearsal_
  * _M:\Coin3d\bin_
  * _M:\Python\bin_

## Details

To build the Magic Lantern components using Microsoft Visual Studio 2022, use the following instructions. Note that the Microsoft Visual Studio C++ v6.0, 2005, 2010 and 2017 instructions may no longer work, but are provided here for historical perspective.

Note that the build artifacts for the 32-bit platform are installed in the "bin" and "lib" directories under $MLE_HOME. 64-bit builds are staged in the "bin64" and "lib64" directories under $MLE_ROOT. The tables below only specify the 64-bit build results.

* * *

### Download Source

The source for the Magic Lantern projects is hosted at Github on the [magic-lantern-studio Organization](https://github.com/orgs/magic-lantern-studio/dashboard). The repositories are set up to use SSH.

The best way to utilize git on Windows platforms is to install the "Git for Windows" [toolchain](https://git-scm.com/download/win). Then use the Github instructions at _[Generating a new SSH key and adding it to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)_ to manage your SSH key.

The Magic Lantern Studio git repositories are comprised of:
* [mle-core-env](https://github.com/magic-lantern-studio/mle-core-env) - Core environment utilities
* [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util) - Core utility library
* [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math) - Core math library
* [mle-core-dwp](https://github.com/magic-lantern-studio/mle-core-dwp) - Core Digital Workprint library and tools
* [mle-core-dpp](https://github.com/magic-lantern-studio/mle-core-dpp) - Core Digital Playprint library and tools
* [mle-core-mlert](https://github.com/magic-lantern-studio/mle-core-mlert) - Core Magic Lantern Runtime library
* [mle-parts](https://github.com/magic-lantern-studio/mle-parts) - Magic Lantern parts (Actor/Role/MediaRef/Set/Stage)
* [mle-atk](https://github.com/magic-lantern-studio/mle-atk) - Authoring tool kit
* [mle-players](https://github.com/magic-lantern-studio/mle-players) - Magic Lantern players (Rehearsal Player)
* [mle-studio](https://github.com/magic-lantern-studio/mle-studio) - Studio components for IDEs (Eclipse)
* [mle-titles](https://github.com/magic-lantern-studio/mle-titles) - Example Magic Lantern titles and applications
* [mle-documentation](https://github.com/magic-lantern-studio/mle-documentation) - Doumentation

To download the source, do the following
~~~~~
$ mkdir Github-MagicLanternStudio
$ cd Github-MagicLanternStudio
$ git clone git@github.com:magic-lantern-studio/mle-core-env.git
$ git clone git@github.com:magic-lantern-studio/mle-core-util.git
$ git clone git@github.com:magic-lantern-studio/mle-core-math.git
$ git clone git@github.com:magic-lantern-studio/mle-core-dwp.git
$ git clone git@github.com:magic-lantern-studio/mle-core-dpp.git
$ git clone git@github.com:magic-lantern-studio/mle-core-mlert.git
$ git clone git@github.com:magic-lantern-studio/mle-parts.git
$ git clone git@github.com:magic-lantern-studio/mle-atk.git
$ git clone git@github.com:magic-lantern-studio/mle-players.git
$ git clone git@github.com:magic-lantern-studio/mle-studio.git
$ git clone git@github.com:magic-lantern-studio/mle-titles.git
$ git clone git@github.com:magic-lantern-studio/mle-documentation.git
~~~~~

#### Stage the Build Environment

The $MLE_HOME directory needs to be staged to the source code downloaded to _Github-MagicLanternStudio_. Use the DOS batch script, _**stagemle.bat**_, found in the _mle-core-env/bin/scripts_ directory:

~~~~~
cd Github-MagicLanternStudio
.\mle-core-env\bin\scripts\stagemle.bat
~~~~~

>[!Note]
> You will have to run stagemle.bat as Administrator in order to create the relevant links (i.e. mklink)

### **Build the Core _util_ Library for Tools**

These instructions build the Core util libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2017 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc15\mleutil.sln"_
  * Visual Studio 2010 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc10\mleutil.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc8\mleutil.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\util\win32\build\msvc6\MleUtil.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**util.lib**_ | _"$MLE_HOME\lib64\tools"_ | Magic Lantern Studio (Release) 
_**utild.lib**_ | _"$MLE_HOME\lib64\tools"_ | Magic Lantern Studio (Debug) 

* * *

### **Build the Core _math_ Libraries**

These instructions build the Core math libraries for the Magic Lantern Studio tools and the Magic Lantern Rehearsal Player. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Core\math\win32\build\msvc15\mlmath.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\math\win32\build\msvc10\mlmath.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\math\win32\build\msvc8\mlmath.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\math\win32\build\msvc6\mlmath.dsw"_ (**Obsolete**) 

The library components that are built for the Magic Lantern SDK (BRender Target Platform) include 

> [!Note]
> The _BRender_ platform has been deprecated. However, the stdcall calling convention may still be built.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlmath.lib**_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern SDK (Floating-point Release) 
_**mlmathd.lib**_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern SDK (Floating-point Debug) 
_**mlfmath.lib**_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern SDK (Fixed-point Release) 
_**mlfmathd.lib**_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern SDK (Fixed-point Debug) 

  
The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlmath.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio (Floating-point Release) 
_**mlmath.lib**_ | _"$MLE_HOME\lib64\tools"_ | Magic Lantern Studio (Floating-point Release)
_**mlmathd.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio (Floating-point Debug)
_**mlmathd.lib**_ | _"$MLE_HOME\lib64\tools"_ | Magic Lantern Studio (Floating-point Debug) 

The library components that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component
------- | ------------------ | ---------
_**mlmath.dll**_ | _"$MLE_HOME\bin64\rehearsal"_  | Magic Lantern Studio (Floating-point Release DLL) 
_**mlmath.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Studio (Floating-point Release DLL Symbols) 
_**mlmathd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Magic Lantern Studio (Floating-point Debug DLL)
_**mlmathd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Studio (Floating-point Debug DLL Symbols) 

* * *

### **Build the Digital Workprint Libraries**

These instructions build the Digital Workprint libraries for the Magic Lantern Studio tools and Rehearsal Player. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc15\DWPAccess.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc10\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc8\DWPAccess.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc6\DWPAccess.dsw"_ (**Obsolete**) 
 
The library components that are built (using **DWP** project) for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DWPBase.lib**_ | _"$MLE_HOME\lib64\tools"_ | DWP Base library, Magic Lantern Studio (Release) 
_**DWPBased.lib**_ | _"$MLE_HOME\lib64\tools"_ | DWP Base library, Magic Lantern Studio (Debug) 
_**DWPType.lib**_ | _"$MLE_HOME\lib64\tools"_ | DWP Type library, Magic Lantern Studio (Release) 
_**DWPTyped.lib**_ | _"$MLE_HOME\lib64\tools"_ | DWP Type library, Magic Lantern Studio (Debug) 
_**DWPModel.lib**_ | _"$MLE_HOME\lib64\tools"_ | DWP Model library, Magic Lantern Studio (Release) 
_**DWPModeld.lib**_ | _"$MLE_HOME\lib64\tools"_ | DWP Model library, Magic Lantern Studio (Debug) 
_**DWP.lib**_ | _"$MLE_HOME\lib64\tools"_ | DWP SDK library, Magic Lantern Studio (Release) In VC6 build, this library contains the DWPBase.lib, DWPType.lib, DWPModel.lib Release libraries 
_**DWPd.lib**_ | _"$MLE_HOME\lib64\tools"_ |DWP SDK library, Magic Lantern Studio (Debug) In VC6 build, this library contains the DWPBased.lib, DWPTyped.lib, DWPModeld.lib Debug libraries 

  
The library components that are built (using **DwpDso** project) for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DWP.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Release DLL)
_**DWP.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Release DLL Symbols) 
_**DWPd.dll**_ | _"$MLE_HOME\bin64\rehearsal_ | DWP SDK library, Magic Lantern Studio (Debug DLL) 
_**DWPd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | DWP SDK library, Magic Lantern Studio (Debug DLL Symbols) 

  
The executable components that are built (using **DwpChecker** project) for the Magic Lantern SDK include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
_**DWPChecker.exe**_ | _"$MLE_HOME\bin64"_ | DWP Validation tool, Magic Lantern Studio (Release) 

* * *

### **Build the Digital Playprint Libraries**

These instructions build the Digital Playprint libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc15\DPPAccess.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc10\DPPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc8\DPPAccess.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc6\DPPAccess.dsw"_ (**Obsolete**) 

The library components that are built (using **DPP** project) for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DPPBase.lib**_ | _"$MLE_HOME\lib64\tools"_ | DPP Base library, Magic Lantern Studio (Release) 
_**DPPBased.lib**_ | _"$MLE_HOME\lib64\tools"_ | DPP Base library, Magic Lantern Studio (Debug) 
_**DPPType.lib**_ | _"$MLE_HOME\lib64\tools"_ | DPP Type library, Magic Lantern Studio (Release) 
_**DPPTyped.lib**_ | _"$MLE_HOME\lib64\tools"_ |DPP Type library, Magic Lantern Studio (Debug) 
_**DPPModel.lib**_ | _"$MLE_HOME\lib64\tools"_ | DPP Model library, Magic Lantern Studio (Release) 
_**DPPModeld.lib**_ | _"$MLE_HOME\lib64\tools"_ | DPP Model library, Magic Lantern Studio (Debug) 
_**DPP.lib**_ | _"$MLE_HOME\lib64\tools"_ | DPP SDK library, Magic Lantern Studio (Release) In VC6 build, this library contains the DPPBase.lib, DPPType.lib, DPPModel.lib Release libraries 
_**DPPd.lib**_ | _"$MLE_HOME\lib64\tools"_ | DPP SDK library, Magic Lantern Studio (Debug) In VC6 build, this library contains the DPPBased.lib, DPPTyped.lib, DPPModeld.lib Debug libraries

* * *

### **Build the Digital Playprint Runtime Library for Tools**

These instructions explain how to build the Digital Playprint runtime component employed by the Magic Lantern Studio mastering tools. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv15\DPPRuntime.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv10\DPPRuntime.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv8\DPPRuntime.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv6\DPPRuntime.dsw"_ (**Obsolete**) 

The library components that are built (using **playprint** and **runtime** projects) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**playprint.lib**_ | _"$MLE_HOME\lib64\tools"_  | Magic Lantern Studio (Release) 
_**playprint.lib**_ | _"$MLE_HOME\lib64\runtime\stdcall"_ | Magic Lantern SDK (BRender Release - **Deprecated**)
_**playprint.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern SDK (Other Release) 
_**playprintd.lib**_ |_"$MLE_HOME\lib64\tools"_  | Magic Lantern Studio (Debug) 
_**playprintd.lib**_ | _"$MLE_HOME\lib64\runtime\stdcall"_ | Magic Lantern SDK (BRender Debug - **Deprecated**) 
_**playprintd.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ |Magic Lantern SDK (Other Debug) 

* * *

### **Build the Mastering Library and Tools**

These instructions explain how to build the Digital Playprint library employed by the Magic Lantern Studio mastering tools. It also explains how to build the mastering tools. 

  * Visual Studio 2017 Solution: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc15\DPPMaster.sln_
  * Visual Studio 2010 Solution: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc10\DPPMaster.sln_ (**Obsolete**)
  * Visual Studio 2005 Solution: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc8\DPPMaster.sln_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc6\DPPMaster.dsw_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DPPGen.lib**_ | _"$MLE_HOME\lib64\tools"_ | Magic Lantern Studio Mastering Library (Release) 
_**DPPGend.lib**_ | _"$MLE_HOME\lib64\tools"_ | Magic Lantern Studio Mastering Library (Debug) 

  
The executable tools that are built include 

Exectuable | Directory Location | Component
---------- | ------------------ | ---------
_**gentables.exe**_ | _"$MLE_HOME\bin64"_ | Generates the tables (source code) for the title (Release) 
_**gengroup.exe**_ | _"$MLE_HOME\bin64"_ | Generates the Group chunks for the DPP (Release) 
_**genscene.exe**_ | _"$MLE_HOME\bin64"_ | Generates the Scene chunks for the DPP (Release) 
_**genmedia.exe**_ | _"$MLE_HOME\bin64"_ | Generates the MediaRef chunks for the DPP (Release) 
_**gendppscript.exe**_ | _"$MLE_HOME\bin64"_ | Generates a TCL script for laying out the DPP (Release) 
_**gendpp.exe**_ | _"$MLE_HOME\bin64"_ | Generates a DPP using the TCL script (Release) 
_**genmakefile.exe**_ | _"$MLE_HOME\bin64"_ | Generates a Makefile for the title (Release)
_**dumpgroup.exe**_ | _"$MLE_HOME\bin64"_ | Dump the contents of a Group chunk (Release) 
_**dumpmedia.exe**_ | _"$MLE_HOME\bin64"_ | Dump the contents of a MediaRef chunk (Release) 
_**dumpscene.exe**_ | _"$MLE_HOME\bin64"_ | Dump the contenst of a Scene chunk (Release) 
_**dumpdpp.exe**_ | _"$MLE_HOME\bin64"_ | Dump the contents of a Digital Playprint (Release)


* * *

### **Build the Magic Lantern Runtime Engine Libraries**

These instructions build the Magic Lantern SDK Runtime Engine libraries for the Win32 platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Core\mlert\win32\build\msvc15\MleRT.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\mlert\win32\build\msvc10\MleRT.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\mlert\win32\build\msvc8\MleRT.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\mlert\win32\build\msvc6\MleRT.dsw"_ (**Obsolete**) 

The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlert.lib**_ | _"$MLE_HOME\lib64\runtime\stdcall"_ | Magic Lantern Runtime Engine (Release) 
_**mlert.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Runtime Engine (Release) 
_**mlertd.lib**_ | _"$MLE_HOME\lib64\runtime\stdcall"_ | Magic Lantern Runtime Engine (Debug)
_**mlertd.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Runtime Engine (Debug)
  
The library components that are built for the Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlert.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Magic Lantern Runtime Engine (Release DLL) 
_**mlert.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Runtime Engine (Release DLL Symbols) 
_**mlertd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Magic Lantern Runtime Engine (Debug DLL)
_**mlertd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Runtime Engine (Debug DLL Symbols)

* * *

### **Build the Magic Lantern Loader Libraries**

On the Windows platform, the loader libraries are built into the Runtime Engine library, _mlert.lib_.

* * *

### **Build the Magic Lantern SDK Properties Distribution**

These instructions discuss how to build the Properties and Digital Workprints for Magic Lantern SDK. 

Preferred way to install Magic Lantern properties:

  1. cd _$MLE_HOME\build\win32_
  2. msbuild build.msvc15.proj /t:BuildProperties64 

This distributes the props header files to _"$MLE_HOME\include\mle"_ and the props workprint files to _"$MLE_HOME\include\workprints"_. 

> [!Note]
> To use msbuild, you will need to open a terminal which initializes the Visual Studio environment. For example, there should be a menu item
> for Visual Studio 2017 entitled "x64 Native Tools Command Prompt for VS 2017" that will open a terminal for the x64 build environment using
> the tools provided by VS 2017.

OR (Legacy Mechanism - Deprecated)

  1. Open a shell that is compatible with the Wizzer Works development environment (e.g. Cygwin bash). 
  2. cd _$MLE_HOME\Parts\props\win32_
  3. make install 

* * *

### **Rehearsal Player Dependency Workaround**

**NOTE**: There are some dependency issues with building the Roles, Sets and Stages for the Rehearsal Player platform. This affects steps X, XI and XIV below. Essentially, there is a circular dependency chain: 

  * Mle2dRole\[d\].dll "depends on" Mle2dSet\[d\].lib 
  * Mle2dSet\[d\].dll "depends on" MleIvStage\[d\].lib and Mle2dRole\[d\].lib 
  * Mle3dSet\[d\].dll "depends on" MleIvStage\[d\].lib 
  * MleIvStage\[d\].dll "depends on" Mle2dRole\[d\].lib and Mle2dSet\[d\].lib and Mle3dSet\[d\].lib 

To break this dependency chain, we need to generate the .lib files independently of when the .dll files are built. 

**Manual Steps**

  1. Build the MleIvStage object files first. This will generate the .obj files but fail to create the MleIvStage\[d\].dll and MleIvStage\[d\].lib files. See section [Build the Magic Lantern SDK Stages](#build-the-magic-lantern-sdk-stages) below for the Microsoft workspace location. 
  2. In a shell window, _cd "$MLE_HOME\Parts\stages\rehearsal\build\msvc15\x64\Debug_. 
  3. Run **"lib.exe /out:MleIvStaged.lib /def *.obj C:\Coin3D\lib\Coin4d.lib"**. This will generate the MleIvStaged.lib file. Copy the library to _$MLE_ROOT\lib64\rehearsal_. 
  4. cd _"$MLE_HOME\Parts\stages\rehearsal\build\msvc15\x64\Release_. 
  5. Run **"lib.exe /out:MleIvStage.lib /def *.obj C:\Coin3D\lib\Coin4.lib"**. This will generate the MleIvStage.lib file. Copy the library to _$MLE_ROOT\lib64\rehearsal_. 
  6. Build the Mle2dRole object files. This will generate the .obj files but fail to create the Mle2dRole\[d\].dll and Mle2dRole\[d\].lib files. See section [Build the Magic Lantern SDK Roles](#build-the-magic-lantern-sdk-roles) below for the Microsoft workspace location. 
  7. In a shell window, cd _"$MLE_HOME\Parts\roles\win32\build\msvc15\x64\Mle2dRoleDebug"_. 
  8. Run **"lib.exe /out:Mle2dRoled.lib /def *.obj C:\Coin3D\lib\Coin4d.lib"**. This will generate the Mle2dRoled.lib file. Copy the library to _$MLE_ROOT\lib64\rehearsal_. 
  9. cd _"$MLE_HOME\Parts\roles\win32\build\msvc15\x64\Mle2dRoleRelease_. 
  10. Run **"lib.exe /out:Mle2dRole.lib /def *.obj C:\Coin3D\lib\Coin4.lib"**. This will generate the Mle2dRole.lib file. Copy the library to _$MLE_ROOT\lib64\rehearsal_. 
  11. Build the Sets. See section [Build the Magic Lantern SDK Sets](#build-the-magic-lantern-sdk-sets) below for the Microsoft workspace location. 

OR 

**Using MSBuild**

  1. cd _$MLE_HOME\build\win32_
  2. msbuild build.msvc15.proj /t:_processStage64 
  3. msbuild build.msvc15.proj /t:_processRoles64 
  4. msbuild build.msvc15.proj /t:BuildRehearsalSets64 

> [!Note]
> To use msbuild or lib.exe, you will need to open a terminal which initializes the Visual Studio environment. For example, there should be a menu item
> for Visual Studio 2017 entitled "x64 Native Tools Command Prompt for VS 2017" that will open a terminal for the x64 build environment using
> the tools provided by VS 2017.

* * *

### **Build the Magic Lantern SDK MediaRefs**

These instructions build the Magic Lantern Media References for the Inventor (Rehearsal) platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc15\MleMediaRefs.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\mediaref\brender\build\msvc15\MleMediaRefs.sln"_ (**Deprecated**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\mediaref\brender\build\msvc10\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc10\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\mediaref\brender\build\msvc8\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc8\MleMediaRefs.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\mediaref\brender\build\msvc6\MleMediaRefs.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\mediaref\rehearsal\build\msvc6\MleMediaRefs.dsw"_ (**Obsolete**) 

  
The library components that are built for the BRender platform include

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**brmrefs.lib**_ | _"$MLE_HOME\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brmrefsd.lib**_ | _"$MLE_HOME\lib64\brender"_ | Magic Lantern Studio SDK (BRender Debug - **Deprecated**) 

  
The media references that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle2dImageMediaRef.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 2D Image MediaRef (Release DLL)
_**Mle2dImageMediaRef.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 2D Image MediaRef (Release DLL Symbols)
_**Mle2dImageMediaRefd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 2D Image MediaRef (Debug DLL)
_**Mle2dImageMediaRefd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 2D Image MediaRef (Debug DLL Symbols)
_**Mle3dColorMapMediaRef.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Color Map MediaRef (Release DLL)
_**Mle3dColorMapMediaRef.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 3D Color Map MediaRef (Release DLL Symbols)
_**Mle3dColorMapMediaRefd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Color Map MediaRef (Debug DLL)
_**Mle3dColorMapMediaRefd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 3D Color Map MediaRef (Debug DLL Symbols)
_**Mle3dModelMediaRef.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Model MediaRef (Release DLL)
_**Mle3dModelMediaRef.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 3D Model MediaRef (Release DLL Symbols)
_**Mle3dModelMediaRefd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Model MediaRef (Debug DLL)
_**Mle3dModelMediaRefd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 3D Model MediaRef (Debug DLL Symbols)
_**Mle3dTextureMapMediaRef.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Texture Map MediaRef (Release DLL)
_**Mle3dTextureMapMediaRef.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 3D Texture Map MediaRef (Release DLL Symbols)
_**Mle3dTextureMapMediaRefd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL)
_**Mle3dTextureMapMediaRefd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL Symbols)

* * *

### **Build the Magic Lantern SDK Roles**

These instructions build the Magic Lantern Roles for the Inventor (Rehearsal) platforms. 

>[!Note]
> The BRender platform has been deprecated.

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\roles\inventor\build\msvc15\MleRoles.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\roles\win32\build\msvc15\MleRoles.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\roles\brender\build\msvc15\brender.sln"_ (**Deprecated**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\roles\brender\build\msvc10\brender.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\roles\inventor\build\msvc10\inventor.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\roles\win32\build\msvc10\MleRoles.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\roles\brender\build\msvc8\brender.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\roles\inventor\build\msvc8\inventor.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\roles\win32\build\msvc8\MleRoles.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\roles\brender\build\msvc6\brender.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\roles\inventor\build\msvc6\inventor.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\roles\win32\build\msvc6\MleRoles.dsw"_ (**Obsolete**) 

  
The library components that are built for the BRender platform include 

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**brroles.lib**_ | _"$MLE_HOME\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brrolesd.lib**_ | _"$MLE_HOME\lib64\brender"_ | Magic Lantern Studio SDK (BRender Debug - **Deprecated**) 

  
The roles that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**ivroles.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Studio SDK(Inventor Release) 
_**ivrolesd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Studio SDK (Inventor Debug) 
_**Mle2dRole.dll**_  | _"$MLE_HOME\bin64\rehearsal"_ | Role for 2-dimensional rendering (Release DLL) 
_**Mle2dRole.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Role for 2-dimensional rendering (Release DLL Symbols) 
_**Mle2dRoled.dll**_  | _"$MLE_HOME\bin64\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL)
_**Mle2dRoled.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL Symbols)
_**Mle2dImageRole.dll**_  | _"$MLE_HOME\bin64\rehearsal"_  | Role for 2-dimensional image (Release DLL)
_**Mle2dImageRole.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Role for 2-dimensional image (Release DLL Symbols) 
_**Mle2dImageRoled.dll**_  | _"$MLE_HOME\bin64\rehearsal"_ | Role for 2-dimensional image(Debug DLL)
_**Mle2dImageRoled.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Role for 2-dimensional image(Debug DLL Symbols)
_**Mle3dRole.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ |Role for 3-dimensional rendering (Release DLL)
_**Mle3dRole.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Role for 3-dimensional rendering (Release DLL Symbols) 
_**Mle3dRoled.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL)
_**Mle3dRoled.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL Symbols)

* * *

### **Build the Magic Lantern SDK Sets**

These instructions build the Magic Lantern Sets for the Inventor (Rehearsal) platform. 

>[!Note]
> The _BRender_ platform has been deprecated.

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\sets\win32\build\msvc15\MleSets.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\sets\brender\build\msvc15\MleSets.sln"_ (**Deprecated**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\sets\brender\build\msvc10\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\sets\win32\build\msvc10\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\sets\brender\build\msvc8\MleSets.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\sets\win32\build\msvc8\MleSets.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\sets\brender\build\msvc6\MleSets.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\sets\win32\build\msvc6\MleSets.dsw"_ (**Obsolete**) 

  
The library components that are built for the BRender platform include 

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**brsets.lib**_ | _"$MLE_HOME\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brsetsd.lib**_ | _"$MLE_HOME\lib64\brender"_ | Magic Lantern Studio SDK (BRender Debug - **Deprecated**) 

  
The sets that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**Mle2dSet.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Set for 2-dimensional rendering (Release Dll)
_**Mle2dSet.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Set for 2-dimensional rendering (Release DLL Symbols) 
_**Mle2dSetd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL) 
_**Mle2dSetd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL Symbols) 
_**Mle3dSet.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Set for 3-dimensional rendering (Release DLL)
_**Mle3dSet.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Set for 3-dimensional rendering (Release DLL Symbols)
_**Mle3dSetd.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL) 
_**Mle3dSetd.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL Symbols) 

* * *

### **Build the Magic Lantern SDK Behavior Packages**

These instructions build the Magic Lantern Behavior Packages for the BRender platform. 

>[!Note]
> The _BRender_ platform has been deprecated.

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc15\MlePackages.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc10\MlePackages.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\packages\win32\build\msvc8\MlePackages.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\packages\win32\build\msvc6\MlePackages.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**pkgs.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Floating-point Release) 
_**pkgsd.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Floating-point Debug) 
_**fpkgs.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK(Fixed-point Release) 
_**fpkgsd.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Fixed-point Debug) 

* * *

### **Build the Magic Lantern SDK Actors**

These instructions build the Magic Lantern Actors for the Inventor platform. 

>[!Note]
> The _BRender_ platform has been deprecated.

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc15\MleActors.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\actors\brender\build\msvc15\MleActors.sln"_ (**Deprecated**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\actors\brender\build\msvc10\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc10\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\actors\brender\build\msvc8\MleActors.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc8\MleActors.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\actors\brender\build\msvc6\MleActors.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\actors\rehearsal\build\msvc6\MleActors.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**actors.lib**_ | _"$MLE_HOME\lib64\runtime\stdcall"_ | Magic Lantern Studio SDK (Release) 
_**actors.lib**_ | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Release) 
_**actorsd.lib**_ | _"$MLE_HOME\lib64\runtime\stdcall"_ | Magic Lantern Studio SDK (Debug)
_**actorsd.lib**_  | _"$MLE_HOME\lib64\runtime\cdecl"_ | Magic Lantern Studio SDK (Debug)
  
The actors that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleEscapeActor.dll**_  | _"$MLE_HOME\bin64\rehearsal"_ | Escape Key Actor (Release DLL)
_**MleEscapeActor.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Escape Key Actor (Release DLL Symbols)
_**MleEscapeActord.dll**_ | _"$MLE_HOME\bin64\rehearsal"_  | Escape Key Actor (Debug DLL) 
_**MleEscapeActord.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Escape Key Actor (Debug DLL Symbols) 
_**Mle3dCameraActor.dl**l_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Camera Actor (Release DLL)
_**Mle3dCameraActor.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ |3D Camera Actor (Release DLL Symbols)
_**Mle3dCameraActord.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | 3D Camera Actor (Debug DLL)
_**Mle3dCameraActord.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | 3D Camera Actor (Debug DLL Symbols) 
_**Mle2dImageActor.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Image Actor (Release DLL)
_**Mle2dImageActor.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Image Actor (Release DLL Symbols)
_**Mle2dImageActord.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Image Actor (Debug DLL)
_**Mle2dImageActord.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Image Actor (Debug DLL Symbols)

* * *

### **Build the Magic Lantern Authoring Toolkit**

These instructions build the Magic Lantern Studio Authoring Toolkit, ATK, for the Inventor platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\ATK\win32\build\msvc15\ATK.sln"_
  * Visual Studio 2010 Solution: _"$MLE_HOME\ATK\win32\build\msvc10\ATK.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\ATK\win32\build\msvc8\ATK.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\ATK\win32\build\msvc6\ATK.dsw"_ (**Obsolete**) 
 
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mleatk.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Studio ATK (Release) 
_**mleatkd.lib**_ |  _"$MLE_HOME\lib64\rehearsal"_ | Magic Lantern Studio ATK (Debug) 

* * *

### **Build the Magic Lantern SDK Stages**

These instructions build the Magic Lantern Stages for the Inventor platform. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc15\MleStages.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Parts\stages\brender\build\msvc15\MleStages.sln"_ (**Deprecated**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\stages\brender\build\msvc10\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc10\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\stages\brender\build\msvc8\MleStages.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc8\MleStages.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\stages\brender\build\msvc6\MleStages.dsw"_ (**Obsolete**) 
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Parts\stages\rehearsal\build\msvc6\MleStages.dsw"_ (**Obsoslete**) 
  
The library components that are built for the BRender platform include

>[!Note]
> The _BRender_ platform has been deprecated.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**pcstage.lib**_ | _"$MLE_HOME\lib64\brender"_ | A common stage library for the Win32 platform (BRender Release - **Deprecated**) 
_**pcstaged.lib**_ | _"$MLE_HOME\lib64\brender"_ | A common stage library for the Win32 platform (BRender Debug - **Deprecated**) 
_**brstage.lib**_ | _"$MLE_HOME\lib64\brender"_ | Magic Lantern Studio SDK (BRender Release - **Deprecated**) 
_**brstaged.lib**_ | _"$MLE_HOME\lib64\brender"_ |Magic Lantern Studio SDK (Brender Debug - **Deprecated**) 

  
The stages that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**MleIvStage.dll**_ | _"$MLE_HOME\bin64\rehearsal"_  | Inventor Stage (Release DLL)
_**MleIvStage.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Inventor Stage (Release DLL Symbols)
_**MleIvStaged.dll**_ | _"$MLE_HOME\bin64\rehearsal"_ | Inventor Stage (Debug DLL)
_**MleIvStaged.lib**_ | _"$MLE_HOME\lib64\rehearsal"_ | Inventor Stage (Debug DLL Symbols)

* * *

### **Build the Magic Lantern Rehearsal Player**

These instructions are used to build the Magic Lantern Rehearsal Player. 

  * Visual Studio 2017 Solution: _"$MLE_HOME\Players\rehearsal\build\msvc15\MlePlayers.sln_
  * Visual Studio 2010 Solution: _"$MLE_HOME\Players\rehearsal\build\msvc10\MlePlayers.sln_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Players\rehearsal\build\msvc8\MlePlayers.sln_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Players\rehearsal\build\msvc6\MlePlayers.dsw_ (**Obsolete**) 

  
The executable components that are built for the Magic Lantern SDK include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
_**player.exe**_ | _"$MLE_HOME\bin64\rehearsal"_ | Magic Lantern Rehearsal Player (Release) 

  
Note: Make sure that _$MLE_HOME\bin64\rehearsal_ is in your environment **PATH**. 

* * *