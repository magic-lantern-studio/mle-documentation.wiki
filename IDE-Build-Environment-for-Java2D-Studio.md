This page discusses how to build the Magic Lantern IDE for Java Standard Edition titles using Eclipse and Ant. 

## Table of Contents
* [Dependencies](#dependencies)
  * [Windows Host Development Dependencies](#windows-host-development-dependencies)
  * [Linux Host Development Dependencies](#linux-host-development-dependencies)
* [Assumptions](#assumptions)
  * [Windows Host Development Assumptions](#windows-host-development-assumptions)
  * [Linux Host Development Assumptions](#linux-host-development-assumptions)
* [Environment Variables](#environment-variables)
* [Details](#details)
  * [Build the Core _util_ Library for Tools](#build-the-core-util-library-for-tools)
    * [Windows Platform Build Instructions](#windows-platform-build-instructions)
    * [Linux Platform Build Instructions](#linux-platform-build-instructions)
  * [Build the Core _math_ Libraries](#build-the-core-math-libraries)
    * [Windows Platform Build Instructions](#windows-platform-build-instructions-1)
    * [Linux Platform Build Instructions](#linux-platform-build-instructions-1)
  * [Build Digital Workprint Reader](#build-digital-workprint-reader)
    * [Windows Platform Build Instructions](#windows-platform-build-instructions-2)
    * [Linux Platform Build Instructions](#linux-platform-build-instructions-2)
  * [Build Plugins for Eclipse IDE](#build-plugins-for-eclipse-ide)
    * [Build codegen Library](#build-codegen-library)
  * [Build Java2D Runtime Engine Libraries](#build-java2d-runtime-engine-libraries)
  * [Generate Java Documentation](#generate-java-documentation)
    * [Build Java Documentation Jar Packages](#build-java-documentation-jar-packages)
  * [Ant Build Environment](#ant-build-environment)
    * [Linux Build Environment](#linux-build-environment)
    * [Windows Build Environment](#windows-build-environment)
  * [Unit Testing](#unit-testing)
* [Test Magic Lantern Java2D Studio](#test-magic-lantern-java2d-studio)
* [Generate Product Package](#generate-product-package)

* * *

## Dependencies

This section identifies dependencies for building the Magic Lantern IDE. 

1.   **Eclipse SDK**, [Eclipse IDE for RCP and RAP Developers](https://www.eclipse.org/downloads/packages/release/2020-03/r/eclipse-ide-rcp-and-rap-developers)
<br>Version: Oxygen.1a (4.7.1a) support is deprecated
2.   **Apache Ant**, version 1.8.0 
3.   **Oracle Java Development Kit (JDK)**, version 1.8.0_111 

### Windows Host Development Dependencies
If Microsoft Windows is being used to develop the Magic Lantern Java2D Studio toolchain, then the following dependencies are requried:

1. **Microsoft Visual Studio 2010** is installed with *Service Pack 1* applied. Note that **Microsoft Visual Studio C++ v6.0** and **Microsoft Visual Studio C++ 2005** are no longer being supported.

### Linux Host Development Dependencies
If Ubuntu Linux is being used to develop the Magic Lantern Java2D Studio toolchain, then the following dependencies are required:

TBD - add sudo calls here.

* * *

## Assumptions

### Windows Host Development Assumptions

Windows platform development makes the following assumptions: 

  * The dependencies above are installed under a Windows drive labeled _"M"_ (e.g. M:). 
  * The Magic Lantern software has been downloaded into the _"M:\Projects\MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"M:\Projects\MagicLantern"_. 
  * You already know how to use the Eclipse IDE .
  * You already know how to create and use Ant build scripts.

### Linux Host Development Assumptions

Linux platform development makes the following assumptions:

  * The Magic Lantern software has been downloaded into the _"$HOME/Projects/MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"$HOME/Projects/MagicLantern"_. 
  * You already know how to use the Eclipse IDE .
  * You already know how to create and use Ant build scripts.

* * *

## Environment Variables

### **_MLE_HOME_ Environment Variable**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"M:\Projects\MagicLantern"_ (for Windows) or _"$HOME/Projects/MagicLantern"_ (for Linux). 

### **_MLE_ROOT_ Environment Variable**

Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"M:/Projects/MagicLantern"_ (for Windows) or _"/opt/MagicLantern"_ (for Linux). 

Note that this variable uses the UNIX-style path delimiter ('/'). 

### **_MLE_WORKPRINTS_ Environment Variable**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _//M/Projects/MagicLantern_ (for Windows) or _"$HOME/Projects/MagicLantern"_ (for Linux). 

The Magic Lantern Studio assumes that the Digital Workprints will be located under the _$MLE_WORKPRINTS/workprints_ directory. 

Note that this variable uses a canonical path style for the drive (i.e. //M/). 

* * *

## Details

This section discusses how to build the Magic Lantern IDE components targeting the Java Standard Edition (J2SE) platform. The Magic Lantern IDE is comprised of the following components: 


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
**com.wizzer.mle.codegen** | The Magic Lantern Code Generation Plug-in | _$(MLE_HOME)\tools\java\com.wizzer.mle.codegen_
**com.wizzer.mle.studio** | The Magic Lantern Core Studio Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio_
**com.wizzer.mle.studio.framework** | The Magic Lantern Utility Framework Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.framework_
**com.wizzer.mle.studio.dwp** | The Magic Lantern Digital Workprint Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.dwp_
**com.wizzer.mle.studio.dpp** | The Magic Lantern Digital Playprint Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.dpp_
**com.wizzer.mle.studio.branding** | The Magic Lantern Branding Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.branding_
**com.wizzer.mle.studio.java2d** | The Magic Lantern Core Java2D Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.java2d_
**com.wizzer.mle.studio.java2d.help** | The Magic Lantern Java2D Help Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.java2d.help_
**com.wizzer.mle.studio.java2d.branding** | The Magic Lantern Java2D Branding Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.java2d.branding_
**com.wizzer.mle.studio.feature** | The Magic Lantern Core Feature | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.feature_
**com.wizzer.mle.studio.java2d.feature** | The Magic Lantern Java2D Feature | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.java2d.feature_

* * *

### **Build the Core _util_ Library for Tools**

These libraries are required by the Digital Workprint Reader below.

#### **Windows Platform Build Instructions**

The following Visual Studio solution will build the Core util libraries for the Magic Lantern Studio tools. 
  
  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\util\win32\build\msvc10\mleutil.sln"_
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\util\win32\build\msvc8\mleutil.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\util\win32\build\msvc6\MleUtil.dsw"_ (**Obsolete**) 

The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**util.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Release) 
_**utild.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Debug) 

#### **Linux Platform Build Instructions**

The instructions for building the Core _util_ library for a Linux platform may be found on the [Build the Core _util_ Library for Tools](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-core-util-library-for-tools) wiki.

* * *

### **Build the Core _math_ Libraries**

These libraries are required by the Digital Workprint Reader below. 

#### **Windows Platform Build Instructions**

The following Visual Studio solution will build the Core math libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\math\win32\build\msvc10\mlmath.sln"_
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\math\win32\build\msvc8\mlmath.sln"_ (**Deprecated**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\math\win32\build\msvc6\mlmath.dsw"_ (**Obsolete**) 

The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlmath.lib**_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern Studio (Floating-point Release DLL)
_**mlmath.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Floating-point Release DLL Symbols)
_**mlmathd.lib**_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern Studio (Floating-point Debug DLL)
_**mlmathd.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Floating-point Debug DLL Symbols)

#### **Linux Platform Build Instructions**

The instructions for building the Core _math_ library for a Linux platform may be found on the [Build the Core _math_ Library for Tools](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-core-math-libraries) wiki.

* * *

### **Build Digital Workprint Reader**

This section describes how to build the native, DWP Reader component used by the Java2D Studio.

#### **Windows Platform Build Instructions**

The following Visual Studio solution will build the DWP Reader.

  * Visual Studio 2010 Solution: "_$MLE_HOME\Studio\plugins\com.wizzer.mle.studio.dwp\src\win32\build\msvc10\JavaDWP.sln_"
  * Visual Studio 2005 Solution: "_$MLE_HOME\Studio\plugins\com.wizzer.mle.studio.dwp\src\win32\build\msvc8\JavaDWP.sln_" (**Deprecated**) 
  * Visual Studio v6.0 Workspace: "_$MLE_HOME\Studio\plugins\com.wizzer.mle.studio.dwp\src\win32\build\msvc6\JavaDWP.dsw_" (**Obsolete**) 

The library of components that are built include 

Executable | Directory Location | Component
---------- | ------------------ | ---------
**DwpReader.dll** | _"$MLE_HOME\Studio\plugins\com.wizzer.mle.studio.dwp\os\win32\x86"_ | Magic Lantern Digital Workprint Reader (Release) 

#### **Linux Platform Build Instructions**

Use these instructions for building the DWP Reader library for the Linux platform.

Import the Eclipse _DwpReader_ project by selecting **"File->Import..."**. This will bring up a _Import_ dialog where you can choose **"Existing Projects into Workspace"** under the **"General"** tree item. Select **"Next>"** button to continue and browse to the _"$MLE_HOME/Studio/DwpReader/linux/DwpReader"_ linux project.

In the Eclipse _ProjectExplorer_, right-click on the _DwpReader_ project and select **"Build Project"** from the pop-up menu.

The library of components that are built include 

Executable | Directory Location | Component
---------- | ------------------ | ---------
**libDwpReader.so** | _"$MLE_HOME/Studio/DwpReader/linux/DwpReader/libDwpReader/.libs/libDwpReader.so"_ | Magic Lantern Digital Workprint Reader (Debug)

The DSO must then be installed in the **com.wizzer.mle.studio.dwp.reader.linux** plugin. To do this, open up a console terminal and type:

~~~~~
$ cd $MLE_HOME/Studio/DwpReader/linux/DwpReader/libDwpReader
$ make install_plugin
~~~~~

_libDwpReader.so_ will be installed into the _"$MLE_HOME/Studio/plugins/com.wizzer.mle.studio.dwp.reader.linux/os/linux/x86_64"_ directory.

* * *

### **Build Plugins for Eclipse IDE**

This section describes how to use Eclipse to build the Magic Lantern IDE for the J2SE Platform. 

Each component provides an Eclipse project to facilitate building the component in Eclipse. To build a component, use the following instructions: 

  1. From the main Eclipse toolbar, select the "_File-&gt;Import..._" menu entry. This will display the _**Import**_ dialog. 
  2. Select the "_Existing Projects into Workspace_" entry found under the _General_ category. 
  3. Select the "_Next&gt;_" button in the _**Import**_ dialog. The dialog should now be displaying the "_**Import Projects"**_ page. 
  4. Select a directory to search for existing Eclipse projects. Use the the "_Browse..._" button. 
  5. The "_Projects:_" widget should now be showing you list of existing projects that are rooted in the directory specified in the above step. Select the project(s) of interest. 
  6. To wrap-up the import, select _Finish_. The project will now be added to your Eclipse Workspace. 

By default, Eclipse will build the component when the project is imported. 

After importing the studio plugins, the Eclipse "Package Explorer" should look like the following image.

[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/MagicLanternJava2dStudioEclipsePackageExplorer.png|Eclipse Package Explorer]]

Figure 1: Eclipse Package Explorer

#### **com.wizzer.mle.studio JAXB Dependency**

The **com.wizzer.mle.studio** plugin is dependent upon JAXB. If this plugin fails to build because of this dependency, try following the instructions described in the [JAXB Dependency](https://github.com/magic-lantern-studio/mle-documentation/wiki/JAXB-Dependency) wiki.

#### **Build codegen Library**

The codegen JAR library needs to be built

Library | Component | Directory Location | Jar Description File 
------- | --------- | ------------------ | --------------------
**com.wizzer.mle.codegen** | Code Generation Library | _$(MLE_HOME)\tools\java\com.wizzer.mle.codegen_ | _codegen.jardesc_, _codegen-linux.jardesc_

To build the Java archive, JAR, file for this component, do the following: 

  1. In Eclipse, open the _Jar Description File_ (e.g. codegen.jardesc) for the corresponding component by double-clicking on the resource in the **Package Explorer** view. This will bring up the **"JAR Export"** wizard. 
  2. Select the _"Next&gt;"_ button which will display the **"JAR Packaging Options"** dialog page. 
  3. Deselect the _"Save the description of this JAR in the workspace"_ button. 
  4. Select the _"Finish"_ button. The corresponding component JAR will be generated and placed in _$MLE_HOME/lib/tools. 

> :information_source: **Note**: Use the "-linux.jardesc" files when building on the Ubuntu Linux development platform.

* * *

### **Build Java2D Runtime Engine Libraries**

This section describes how to build the Java libraries for the Runtime Engine and title parts. 

The library of components that are built include 

Library | Component | Directory Location | Jar Description File 
------- | --------- | ------------------ | --------------------
**com.wizzer.mle.runtime** | Core Runtime Engine Library | _$MLE_HOME\Core\mlert\java\com.wizzer.mle.runtime_ | _mlert.jardesc_, _mlert-linux.jardesc_
**com.wizzer.mle.math** | Math Runtime Engine Library | _$MLE_HOME\Core\math\java\com.wizzer.mle.math_ | _mlmath.jardesc_, _mlmath-linux.jardesc_
**com.wizzer.mle.parts** | Parts Runtime Engine Library | _$MLE_HOME\Parts\base\java\com.wizzer.mle.parts_ | _parts.jardesc_, _parts-linux.jardesc_
**com.wizzer.mle.parts.actors** | Actors Runtime Engine Library | _$MLE_HOME\Parts\actors\java\com.wizzer.mle.parts.actors_ | _actors.jardesc_, _actors-linux.jardesc_
**com.wizzer.mle.parts.mrefs** | Media Reference Runtime Engine Library | _$MLE_HOME\Parts\mrefs\java\com.wizzer.mle.parts.mrefs_ | _mrefs.jardesc_, _mrefs-linux.jardesc_
**com.wizzer.mle.parts.props** | Properties Runtime Engine Library | _$MLE_HOME\Parts\props\java\com.wizzer.mle.parts.props_ | _props.jardesc_, _props-linux.jardesc_
**com.wizzer.mle.parts.roles** | Roles Runtime Engine Library | _$MLE_HOME\Parts\roles\java\com.wizzer.mle.parts.roles_ | _roles.jardesc_, _roles-linux.jardesc_
**com.wizzer.mle.parts.sets** | Sets Runtime Engine Library | _$MLE_HOME\Parts\sets\java\com.wizzer.mle.parts.sets_ | _sets.jardesc_, _sets-linux.jardesc_
**com.wizzer.mle.parts.stages** | Stages Runtime Engine Library | _$MLE_HOME\Parts\stages\java\com.wizzer.mle.parts.stages_ | _stages.jardesc_, _stages-linux.jardesc_

  
To build the Java archive, JAR, file for each component, do the following: 

  1. In Eclipse, open the _Jar Description File_ (e.g. mlmath.jardesc) for the corresponding component by double-clicking on the resource in the **Package Explorer** view. This will bring up the **"JAR Export"** wizard. 
  2. Select the _"Next&gt;"_ button which will display the **"JAR Packaging Options"** dialog page. 
  3. Deselect the _"Save the description of this JAR in the workspace"_ button. 
  4. Select the _"Finish"_ button. The corresponding component JAR will be generated and placed in _$MLE_HOME/lib/runtime_. 

> :information_source: **Note**: Use the "-linux.jardesc" files when building on the Ubuntu Linux development platform.

* * *

### **Generate Java Documentation**

This section describes how to generate the Java documentation for the Runtime Engine and title parts.

For each component, do the following:

  1. In Eclipse, select the _javadoc.xml_ (for linux: _javadoc-linux.xml_) for the corresponding component by right-clicking on the resource in the **Package Explorer** view.
  2. Then choose **"Run As->Ant Build"** to run the XML Ant script.

The HTML documentation will be generated under the package's _"doc"_ directory.

> :information_source: **Note**: you may need to refresh the "Package Explorer" view in Eclipse
> to see the new "doc" directory containing the new HTML documentation.

Package | Directory Location | Ant Build File 
------- | ------------------ | --------------------
**com.wizzer.mle.runtime** | _$MLE_HOME\Core\mlert\java\com.wizzer.mle.runtime\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.math** | _$MLE_HOME\Core\math\java\com.wizzer.mle.math\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.parts** | _$MLE_HOME\Parts\base\java\com.wizzer.mle.parts\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.parts.actors** | _$MLE_HOME\Parts\actors\java\com.wizzer.mle.parts.actors\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.parts.mrefs** | _$MLE_HOME\Parts\mrefs\java\com.wizzer.mle.parts.mrefs\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.parts.props** | _$MLE_HOME\Parts\props\java\com.wizzer.mle.parts.props\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.parts.roles** | _$MLE_HOME\Parts\roles\java\com.wizzer.mle.parts.roles\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.parts.sets** | _$MLE_HOME\Parts\sets\java\com.wizzer.mle.parts.sets\doc_ | _javadoc.xml_, _javadoc-linux.xml_
**com.wizzer.mle.parts.stages** | _$MLE_HOME\Parts\stages\java\com.wizzer.mle.parts.stages\doc_ | _javadoc.xml_, _javadoc-linux.xml_

#### **Build Java Documentation Jar Packages**

For distribution, the HTML documentation should be archived into Jar files.

The archive of documentation that should be built include 

Package | Directory Location | Jar Description File 
------- | ------------------ | --------------------
**com.wizzer.mle.runtime** | _$MLE_HOME\Core\mlert\java\com.wizzer.mle.runtime_ | _mlertdoc.jardesc_, _mlertdoc-linux.jardesc_
**com.wizzer.mle.math** | _$MLE_HOME\Core\math\java\com.wizzer.mle.math_ | _mlmathdoc.jardesc_, _mlmathdoc-linux.jardesc_
**com.wizzer.mle.parts** | _$MLE_HOME\Parts\base\java\com.wizzer.mle.parts_ | _partsdoc.jardesc_, _partsdoc-linux.jardesc_
**com.wizzer.mle.parts.actors** | _$MLE_HOME\Parts\actors\java\com.wizzer.mle.parts.actors_ | _actorsdoc.jardesc_, _actorsdoc-linux.jardesc_
**com.wizzer.mle.parts.mrefs** | _$MLE_HOME\Parts\mrefs\java\com.wizzer.mle.parts.mrefs_ | _mrefsdoc.jardesc_, _mrefsdoc-linux.jardesc_
**com.wizzer.mle.parts.props** | _$MLE_HOME\Parts\props\java\com.wizzer.mle.parts.props_ | _propsdoc.jardesc_, _propsdoc-linux.jardesc_
**com.wizzer.mle.parts.roles** | _$MLE_HOME\Parts\roles\java\com.wizzer.mle.parts.roles_ | _rolesdoc.jardesc_, _rolesdoc-linux.jardesc_
**com.wizzer.mle.parts.sets** | _$MLE_HOME\Parts\sets\java\com.wizzer.mle.parts.sets_ | _setsdoc.jardesc_, _setsdoc-linux.jardesc_
**com.wizzer.mle.parts.stages** | _$MLE_HOME\Parts\stages\java\com.wizzer.mle.parts.stages_ | _stagesdoc.jardesc_, _stagesdoc-linux.jardesc_

To build the Java documentation archive file for each component, do the following: 

  1. In Eclipse, open the _Jar Description File_ (e.g. mlmathdoc.jardesc) for the corresponding component by double-clicking on the resource in the **Package Explorer** view. This will bring up the **"JAR Export"** wizard. 
  2. Select the _"Next&gt;"_ button which will display the **"JAR Packaging Options"** dialog page. 
  3. Deselect the _"Save the description of this JAR in the workspace"_ button. 
  4. Select the _"Finish"_ button. The corresponding component JAR will be generated and placed in _$MLE_HOME/lib/runtime_. 

> :information_source: **Note**: Use the "-linux.jardesc" files when building on the Ubuntu Linux development platform.

* * *

### **Ant Build Environment**

See the instructions on the [Ant BuildEnvironment for IDE J2SE Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Ant-Build-Environment-for-IDE-J2SE-Platform) wiji page.

#### **Linux Build Environment**

On Linux, make sure to install the ant libraries:

````
sudo apt update
sudo apt install ant ant-contrib
````

##### **Generate Ant build.xml Configurations**

These instructions use the Eclipse environment to build the Jars. Because Eclipse may be installed in different locations for individual, local development platforms, the _build.xml_ file must first be created for the project. Use the [Ant build.xml File Generation](https://github.com/magic-lantern-studio/mle-documentation/wiki/Ant-build.xml-File-Generation) instructions to generate an Ant build configuration.

> :information_source: **Note**: The must be done for each of the Java projects.

##### **Build com.wizzer.mle.math** Jar

The following instructions will build the project, if necessary, and then create the **mlmath.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Core/math/java/com.wizzer.mle.math
ant create-jar
````

##### **Build com.wizzer.mle.runtime** Jar

The following instructions will build the project, if necessary, and then create the **mlert.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Core/mlert/java/com.wizzer.mle.runtime
ant create-jar
````

##### **Build com.wizzer.mle.parts** Jar

The following instructions will build the project, if necessary, and then create the **parts.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/base/java/com.wizzer.mle.parts
ant create-jar
````

##### **Build com.wizzer.mle.parts.actors** Jar

The following instructions will build the project, if necessary, and then create the **actors.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/actors/java/com.wizzer.mle.parts.actors
ant create-jar
````

##### **Build com.wizzer.mle.parts.mrefs** Jar

The following instructions will build the project, if necessary, and then create the **mrefs.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/mediaref/java/com.wizzer.mle.parts.mrefs
ant create-jar
````

##### **Build com.wizzer.mle.parts.props** Jar

The following instructions will build the project, if necessary, and then create the **props.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/props/java/com.wizzer.mle.parts.props
ant create-jar
````

##### **Build com.wizzer.mle.parts.roles** Jar

The following instructions will build the project, if necessary, and then create the **roles.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/roles/java/com.wizzer.mle.parts.roles
ant create-jar
````

##### **Build com.wizzer.mle.parts.sets** Jar

The following instructions will build the project, if necessary, and then create the **sets.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/sets/java/com.wizzer.mle.parts.sets
ant create-jar
````

##### **Build com.wizzer.mle.parts.stages** Jar

The following instructions will build the project, if necessary, and then create the **stages.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/stages/java/com.wizzer.mle.parts.stages
ant create-jar
````

### ** Windows Build Environment**

TBD

* * *

### **Unit Testing**

The following unit tests are available for testing the Java2D Runtime Engine components:

* [[Magic Lantern Java2D Runtime Engine Unit Tests]]

* * *

# **Test Magic Lantern Java2D Studio**

In order to test the Magic Lantern Java2D Studio IDE toolchain from within the Eclipse development environment, follow the documentation on the [[Test Magic Lantern Java2D Studio]] wiki page.

# **Generate Product Package**
A product definition for creating a distribution package is available in the **com.wizzer.mle.studio.java2d.branding** plugin.  It is called java2dstudio.product. More information can be found on the [[Package Magic Lantern Java2D Studio]] wiki page.