This page discusses how to build the Magic Lantern SDK for Microsoft Win32 platforms using MSBuild. Instructions for building the Magic Lantern SDK for Microsoft platforms using Visual Studio can be found at [[SDK Build Environment using Microsoft Visual Studio]].

## Table of Contents
* [Dependencies](#dependencies)
* [Assumptions](#assumptions)
* [Enivronment Variables](#environment-variables)
* [Details](#details)
  * [Download Source](#download-source)
  * [64-bit Platform Target](#64-bit-platform-target)
  * [32-bit Platform Target (Deprecated)](#32-bit-platform-target-deprecated)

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
  * You already know how to use Microsoft Visual Studio 2022 (Microsoft Visual Studio C++ v6.0, 2005, 2010 and 2017 are no longer supported). 

## Environment Variables

### **_MLE_HOME_ Environment Variable**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"M:\projects\MagicLantern"_. 

### **_MLE_ROOT_ Environment Variable**

Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"M:/projects/MagicLantern"_. 

>[!Note]
> This variable uses the UNIX-style path delimiter ('/'). 

### **_MLE_WORKPRINTS_ Environment Variable**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _//M/projects/MagicLantern/include_. 

The Magic Lantern Studio assumes that the Digital Workprints will be located under the _$MLE_WORKPRINTS/workprints_ directory. 

>[!Note]
> This variable uses a canonical path style for the drive (i.e. //M/). 

### **_MLEDEV_CORE_ Environment Variable (Optional)**

Set the **MLEDEV_CORE** variable to the development directory where the Core library source is. This value will most likely be _$MLE_HOME\Core_. 

### **_MLEDEV_DWP_ Environment Variable (Optional)**

Set the **MLEDEV_DWP** variable to the development directory where the Digital Workprint library source is. This value will most likely be _$MLE_HOME\DigitalWorkprint_. 

### **_MLEDEV_DPP_ Environment Variable (Optional)**

Set the **MLEDEV_DPP** variable to the development directory where the Digital Playprint library source is. This value will most likely be _$MLE_HOME\DigitalPlayprint_. 

### PYTHON_HOME Environment Variable
Set the **PYTHON_HOME** variable to the installation directory for Python. For these instructions, use _M:\Python_.

### **_COINDIR_ Environment Variable**

Set the **COINDIR** variable to the installation directory for _Coin3D_. For these instructions, use _M:\Coin3D_. 

### **_FREEIMAGEDIR_ Environment Variable**

Set the **FREEIMAGEDIR** variable to the installation directory for _FreeImage_. For these instructions, use _M:\FreeImage\Dist_. 

### **_BRENDER_PATH_ Environment Variable (Ignore)**

Set the **BRENDER_PATH** variable to the installation directory for _BRender_. For these instructions, use _M:\BRENDER\V1_2_1\DAT_. 

>[!Note]
> The _BRender_ target is **Obsolete** and only available on a 32-bit platform.

### **_PATH_ Environment Variable**

Make sure the following paths are part of the **PATH** environment variable. 

  * _M:\projects\MagicLantern\bin_
  * _M:\projects\MagicLantern\bin\rehearsal_
  * _M:\Coin3d\bin_
  * _M:\Python\bin_

## Details

To build the Magic Lantern components using Microsoft Visual Studio 2022 MSBuild, use the following instructions. Note that the Microsoft Visual Studio C++ v6.0, 2005, 2010 and 2017 instructions may no longer work, but are provided here for historical perspective.

64-bit builds are staged in the "bin64" and "lib64" directories under $MLE_ROOT. The tables below only specify the 64-bit build results.

>[!Note]
> The build artifacts for the 32-bit platform would be installed in the "bin" and "lib" directories under $MLE_ROOT.
> However, targets for the 32-bit platform have been removed from _build.msvc17.proj_.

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
* [mle-documentation](https://github.com/magic-lantern-studio/mle-documentation) - Documentation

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

### 64-bit Platform Target

To build the SDK for a 64-bit platform, do the following:

1. Run the Visual Studio Command Prompt (x64 Native Tools Command Prompt for VS 2022) tool.
2. In the command window, cd *%MLE_HOME%\build\win32* directory.
3. Run "***msbuild build.msvc17.proj /t:BuildSDK64***"
4. Run "***msbuild build.msvc17.proj /t:BuildRehearsal64***"

See [[Microsoft MSBuild 64-bit Targets]] for more information concerning available build targets.

### 32-bit Platform Target (Deprecated)

To build the SDK for a 32-bit platform, do the following:

1. Run the Visual Studio Command Prompt (x86 Native Tools Command Prompt for VS 2017) tool.
2. In the command window, cd *%MLE_HOME%\build\win32* directory.
3. Run "***msbuild build.msvc15.proj /t:BuildSDK32***"
4. Run "***msbuild build.msvc15.proj /t:BuildRehearsal32***"

See [[Microsoft MSBuild 32-bit Targets]] for more information concerning available build targets.