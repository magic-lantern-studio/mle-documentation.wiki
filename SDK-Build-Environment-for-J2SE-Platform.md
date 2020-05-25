This page discusses how to build the Magic Lantern SDK for Java Standard Edition platforms using Eclipse and Ant. 

## Table of Contents
* [Dependencies](#dependencies)
* [Assumptions](#assumptions)
* [Environment Variables](#environment-variables)
* [Details](#details)
  * Setup Build Environment
    * [Install Common Build Environment Dependencies](#install-common-build-environment-dependencies)
    * [Install Eclipse IDE for RCP Developers](#install-eclipse-ide-for-rcp_developers)
  * Build SDK Source Code
    * [Eclipse Build Environment](#eclipse-build-environment)
    * [Construct Jar Packages](#construct-jar-packages)
      * [Windows Host](#windows-host-3)
      * [Linux Host](#linux-host-3)
    * [Ant Build Environment](#ant-build-environment)

## Dependencies

This section identifies dependencies for building the Magic Lantern SDK for the J2SE Platform. 

  1. Ubuntu 18.04 LTS 64-bit operating system.
  2. Eclipse IDE for RCP Developers (version 3.5.2)
      * Instructions assume that the installation directory is ~/bin/eclipse.
      * The most recent version can be found at http://www.eclipse.org/downloads/.
  3. GNU g++ toolchain.
  4. Oracle Java Development Kit (JDK), version 1.8.0_221
  5. Apache Ant toolchain (version 1.10.5)
  6. Version 8.6.4.1 of ActiveTcl from ActiveState is installed. This build environment has been tested with binary build 299124.
      * Instructions assume that the installation directory is ~/bin/ActiveTcl-8.6.
      * Tcl is required by the mastering process to create a Digital Playprint.
      * The most recent version can be found at http://www.activestate.com/activetcl/downloads

## Assumptions

These instructions assume the following 

  * The dependencies above are installed under a Windows drive labeled _"M"_ (e.g. M:). 
  * The Magic Lantern software has been downloaded into the _"M:\projects\MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"M:\projects\MagicLantern"_. 
  * You already know how to use the Eclipse IDE 
  * You already know how to create and use Ant build scripts 

## Environment Variables

### **_MLE_HOME_ Environment Variable**

#### **Windows Host**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"M:\projects\MagicLantern"_. 

#### **Linux Host**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"$HOME/projects/MagicLantern"_. 

### **_MLE_ROOT_ Environment Variable**

#### **Windows Host**
Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"M:/projects/MagicLantern"_. 

Note that this variable uses the UNIX-style path delimiter ('/'). 

#### **Linux Host**

Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"/opt/MagicLantern"_. 

### **_MLE_WORKPRINTS_ Environment Variable**

#### **Windows Host**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _//M/projects/MagicLantern_. 

The Magic Lantern Studio assumes that the Digital Workprints will be located under the _$MLE_WORKPRINTS/workprints_ directory. 

Note that this variable uses a canonical path style for the drive (i.e. //M/). 

#### **Linux Host**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _$HOME/projects/MagicLantern_. 

## Details

This section discusses how to build the Magic Lantern SDK components targeting the Java Standard Edition (J2SE) platform. The Magic Lantern SDK is comprised of the following components: 


Component | Description | Location 
--------- | ----------- | --------
**com.wizzer.mle.runtime** | The Magic Lantern Runtime Engine | _$(MLE_HOME)\Core\mlert\java\com.wizzer.mle.runtime_
**com.wizzer.mle.math** | The Magic Lantern Math Library | _$(MLE_HOME)\Core\math\java\com.wizzer.mle.math_
**com.wizzer.mle.parts** | The Magic Lantern Core Parts Library | _$(MLE_HOME)\Parts\base\java\com.wizzer.mle.parts_
**com.wizzer.mle.parts.actors** | The Magic Lantern Core Actor Library | _$(MLE_HOME)\Parts\actors\java\com.wizzer.mle.parts.actors_
**com.wizzer.mle.parts.props** | The Magic Lantern Core Property Library | _$(MLE_HOME)\Parts\props\java\com.wizzer.mle.parts.props_
**com.wizzer.mle.parts.roles** | The Magic Lantern Core Role Library | _$(MLE_HOME)\Parts\roles\java\com.wizzer.mle.parts.j2d_
**com.wizzer.mle.parts.mrefs** | The Magic Lantern Core Media Reference Library | _$(MLE_HOME)\Parts\mediaref\java\com.wizzer.mle.parts.mrefs_
**com.wizzer.mle.parts.sets** | The Magic Lantern Core Set Library | _$(MLE_HOME)\Parts\sets\java\com.wizzer.mle.parts.sets_
**com.wizzer.mle.parts.stages** | The Magic Lantern Core Stage Library | _$(MLE_HOME)\Parts\stages\java\com.wizzer.mle.parts.stages_

* * *

### **Install Common Build Environment Dependencies**

#### **Windows Host**

TBD

#### **Linux Host**

Before proceeding, make sure that you have installed and configured the [Common Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Common-Build-Environment-for-Linux-Platform).

* * *

### **Install Eclipse IDE for RCP Developers**

The Eclipse development toolchain needs to be installed on the Ubuntu host development platform:

  1. tar -xvzf eclipse-inst-linux64.tar.gz -C ~/bin
  2. cd ~/bin/eclipse-installer
  3. ./eclipse-inst
  4. Choose "Eclipse IDE for C/C++ Developers" from the list of choices in **eclipseinstaller** dialog.
  5. Modify the configuration parameters in the C/C++ IDE installation page (if desired) and select **INSTALL**.

* * *

### **Eclipse Build Environment**

This section describes how to use Eclipse to build the Magic Lantern SDK for the J2SE Platform. 

Each component provides an Eclipse project to facilitate building the component in Eclipse. To build a component, use the following instructions: 

  1. From the main Eclipse toolbar, select the "_File-&gt;Import..._" menu entry. This will display the _**Import**_ dialog. 
  2. Select the "_Existing Projects into Workspace_" entry found under the _General_ category. 
  3. Select the "_Next&gt;_" button in the _**Import**_ dialog. The dialog should now be displaying the "_**Import Projects"**_ page. 
  4. Select a directory to search for existing Eclipse projects. Use the the "_Browse..._" button. 
  5. The "_Projects:_" widget should now be showing you list of existing projects that are rooted in the directory specified in the above step. Select the project(s) of interest. 
  6. To wrap-up the import, select _Finish_. The project will now be added to your Eclipse Workspace. 

By default, Eclipse will build the component when the project is imported. 

### **Construct Jar Packages**

#### **Windows Host**

The *.jar* files can be constructed by using the Eclispe Jar descriptors provided with the above Eclipse projects.

Component | Jar Descriptor | Location 
--------- | ----------- | --------
**com.wizzer.mle.runtime** | mlert.jardesc | _M:/projects/MagicLantern/lib/runtime/mlert.jar_
**com.wizzer.mle.math** | mlmath.jardesc | _M:/projects/MagicLantern/lib/runtime/mlert.jar_
**com.wizzer.mle.parts** | parts.jardesc | _M:/projects/MagicLantern/lib/runtime/parts.jar_
**com.wizzer.mle.parts.actors** | actors.jardesc | _M:/projects/MagicLantern/lib/runtime/actors.jar_
**com.wizzer.mle.parts.props** | parts.desc | _M:/projects/MagicLantern/lib/runtime/parts.jar_
**com.wizzer.mle.parts.roles** | roles.desc | _M:/projects/MagicLantern/lib/runtime/roles.jar_
**com.wizzer.mle.parts.mrefs** | mrefs.desc | _M:/projects/MagicLantern/lib/runtime/mrefs.jar_
**com.wizzer.mle.parts.sets** | sets.desc | _M:/projects/MagicLantern/lib/runtime/sets.jar_
**com.wizzer.mle.parts.stages** | stages.desc | _M:/projects/MagicLantern/lib/runtime/stages.jar_

#### **Linux Host**

The *.jar* files can be constructed by using the Eclispe Jar descriptors provided with the above Eclipse projects.

Component | Jar Descriptor | Location 
--------- | ----------- | --------
**com.wizzer.mle.runtime** | mlert-linux.jardesc | _$HOME/projects/MagicLantern/lib/java/mlert.jar_
**com.wizzer.mle.math** | mlmatht-linux.jardesc | _$HOME/projects/MagicLantern/lib/java/mlert.jar_
**com.wizzer.mle.parts** | partst-linux.jardesc | _$HOME/projects/MagicLantern/lib/java/parts.jar_
**com.wizzer.mle.parts.actors** | actorst-linux.jardesc | _$HOME/projects/MagicLantern/lib/java/actors.jar_
**com.wizzer.mle.parts.props** | partst-linux.desc | _$HOME/projects/MagicLantern/lib/java/parts.jar_
**com.wizzer.mle.parts.roles** | rolest-linux.desc | _$HOME/projects/MagicLantern/lib/java/roles.jar_
**com.wizzer.mle.parts.mrefs** | mrefst-linux.desc | _$HOME/projects/MagicLantern/lib/java/mrefs.jar_
**com.wizzer.mle.parts.sets** | setst-linux.desc | _$HOME/projects/MagicLantern/lib/java/sets.jar_
**com.wizzer.mle.parts.stages** | stagest-linux.desc | _$HOME/projects/MagicLantern/lib/java/stages.jar_

### **Ant Build Environment**

This section will describe how to use the Ant build scripts to build the Magic Lantern SDK for the J2SE Platform. 
