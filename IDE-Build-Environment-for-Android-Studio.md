This page discusses how to build the Magic Lantern IDE for Android titles using Eclipse and Ant. 

[TOC]

## Dependencies

This section identifies dependencies for building the Magic Lantern IDE. 

  1. **Microsoft Visual Studio C++ v6.0** is installed with _Service Pack 6_ applied or **Microsoft Visual Studio 2005** is installed with _Service Pack 2_ applied. 
  2. **Eclipse for RCP/Plug-in Developers**, version 3.7 (or later) 
  3. **Apache Ant**, version 1.8.0 
  4. **Oracle Java Development Kit (JDK)**, version 1.6.0_16 

## Assumptions

These instructions assume the following 

  * The dependencies above are installed under a Windows drive labeled _"M"_ (e.g. M:). 
  * The Magic Lantern software has been downloaded into the _"M:\projects\MagicLantern"_ directory and the **MLE_HOME** environment variable is set to _"M:\projects\MagicLantern"_. 
  * You already know how to use the Eclipse IDE 
  * You already know how to create and use Ant build scripts 

## Environment Variables

### **_MLE_HOME_ Environment Variable**

Set the variable **MLE_HOME** to reference the home of the Magic Lantern source. This document assumes that it is set to _"M:\projects\MagicLantern"_. 

### **_MLE_ROOT_ Environment Variable**

Set the variable **MLE_ROOT** to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to _"M:/projects/MagicLantern"_. 

Note that this variable uses the UNIX-style path delimiter ('/'). 

### **_MLE_WORKPRINTS_ Environment Variable**

Set the variable **MLE_WORKPRINTS** to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to _//M/projects/MagicLantern_. 

The Magic Lantern Studio assumes that the Digital Workprints will be located under the _$MLE_WORKPRINTS/workprints_ directory. 

Note that this variable uses a canonical path style for the drive (i.e. //M/). 

## Details

This section discusses how to build the Magic Lantern IDE components targeting the Android platform. The Magic Lantern IDE is comprised of the following components: 


Component | Description | Location 
--------- | ----------- | --------
**com.wizzer.mle.runtime** | The Magic Lantern Runtime Engine | _$(MLE_HOME)\Core\mlert\android\com.wizzer.mle.runtime_
**com.wizzer.mle.math** | The Magic Lantern Math Library | _$(MLE_HOME)\Core\math\android\com.wizzer.mle.math_
**com.wizzer.mle.parts** | The Magic Lantern Core Parts Library | _$(MLE_HOME)\Parts\base\android\com.wizzer.mle.parts_
**com.wizzer.mle.parts.actors** | The Magic Lantern Core Actor Library | _$(MLE_HOME)\Parts\actors\android\com.wizzer.mle.parts.actors_
**com.wizzer.mle.parts.props** | The Magic Lantern Core Property Library | _$(MLE_HOME)\Parts\props\android\com.wizzer.mle.parts.props_
**com.wizzer.mle.parts.roles** | The Magic Lantern Core Role Library | _$(MLE_HOME)\Parts\roles\android\com.wizzer.mle.parts.j2d_
**com.wizzer.mle.parts.mrefs** | The Magic Lantern Core Media Reference Library | _$(MLE_HOME)\Parts\mediaref\android\com.wizzer.mle.parts.mrefs_
**com.wizzer.mle.parts.sets** | The Magic Lantern Core Set Library | _$(MLE_HOME)\Parts\sets\android\com.wizzer.mle.parts.sets_
**com.wizzer.mle.parts.stages** | The Magic Lantern Core Stage Library | _$(MLE_HOME)\Parts\stages\android\com.wizzer.mle.parts.stages_
**com.wizzer.mle.codegen** | The Magic Lantern Code Generation Plug-in | _$(MLE_HOME)\tools\java\com.wizzer.mle.codegen_
**com.wizzer.mle.studio** | The Magic Lantern Core Studio Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio_
**com.wizzer.mle.studio.framework** | The Magic Lantern Utility Framework Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.framework_
**com.wizzer.mle.studio.dwp** | The Magic Lantern Digital Workprint Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.dwp_
**com.wizzer.mle.studio.dpp** | The Magic Lantern Digital Playprint Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.dpp_
**com.wizzer.mle.studio.branding** | The Magic Lantern Branding Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.branding_
**com.wizzer.mle.studio.android** | The Magic Lantern Core Android Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.android_
**com.wizzer.mle.studio.android.help** | The Magic Lantern Android Help Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.android.help_
**com.wizzer.mle.studio.android.branding** | The Magic Lantern Android Branding Plug-in | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.android.branding_
**com.wizzer.mle.studio.feature** | The Magic Lantern Core Feature | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.feature_
**com.wizzer.mle.studio.android.feature** | The Magic Lantern Android Feature | _$(MLE_HOME)\Studio\plugins\com.wizzer.mle.studio.android.feature_

* * *

### **Build the Core _util_ Library for Tools**

These instructions build the Core util libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2005 Solution&nbsp;: _"$MLE_HOME\Core\util\win32\build\msvc8\mleutil.sln"_
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\util\win32\build\msvc6\MleUtil.dsw"_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**util.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Release) 
_**utild.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Debug) 

  
These libraries are required by the Digital Workprint Reader below. 

* * *

### **Build the Core _math_ Libraries**

These instructions build the Core math libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\math\win32\build\msvc8\mlmath.sln"_
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\math\win32\build\msvc6\mlmath.dsw"_ (**Obsolete**) 

  
The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component
------- | ------------------ | ---------
_**mlmath.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Floating-point Release) 
_**mlmathd.lib**_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern Studio (Floating-point Debug) 

  
These libraries are required by the Digital Workprint Reader below. 

* * *

### **Build the Digital Workprint Libraries**

These instructions build the Digital Workprint libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc8\DWPAccess.sln"_
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalWorkprint\lib\win32\build\msvc6\DWPAccess.dsw"_ (**Obsolete**) 

  
The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DWPBase.lib**_ | _"$MLE_HOME\lib\tools"_ | DWP Base library, Magic Lantern Studio (Release) 
_**DWPBased.lib**_ | _"$MLE_HOME\lib\tools"_ |DWP Base library, Magic Lantern Studio (Debug) 
_**DWPType.lib**_ | _"$MLE_HOME\lib\tools"_ | DWP Type library, Magic Lantern Studio (Release) 
_**DWPTyped.lib**_ | _"$MLE_HOME\lib\tools"_ | DWP Type library, Magic Lantern Studio (Debug) 
_**DWPModel.lib**_ | _"$MLE_HOME\lib\tools"_ | DWP Model library, Magic Lantern Studio (Release) 
_**DWPModeld.lib**_ | _"$MLE_HOME\lib\tools"_ | DWP Model library, Magic Lantern Studio (Debug) 
_**DWP.lib**_ | _"$MLE_HOME\lib\tools"_ | DWP SDK library, Magic Lantern Studio (Release) In VC6 build, this library contains the DWPBase.lib, DWPType.lib, DWPModel.lib Release libraries 
_**DWPd.lib**_ | _"$MLE_HOME\lib\tools"_ | DWP SDK library, Magic Lantern Studio (Debug) In VC6 build, this library contains the DWPBased.lib, DWPTyped.lib, DWPModeld.lib Debug libraries 

  
The executable components that are built for the Magic Lantern SDK include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
DWPChecker.exe | _"$MLE_HOME\bin"_ | DWP Validation tool, Magic Lantern Studio (Release) 

  
These libraries are required by the Digital Workprint Reader below. 

* * *

### ** Build Digital Workprint Reader**

This section describes how to build the native, DWP Reader component used by the Android Studio. 

  * Visual Studio 2005 Solution: "_$MLE_HOME\Studio\plugins\com.wizzer.mle.studio.dwp\src\win32\build\msvc8\JavaDWP.sln_" 
  * Visual Studio v6.0 Workspace: "_$MLE_HOME\Studio\plugins\com.wizzer.mle.studio.dwp\src\win32\build\msvc6\JavaDWP.dsw_" 

The library of components that are built include 

Executable | Directory Location | Component 
---------- | ------------------ | ---------
**DwpReader.dll** | _"$MLE_HOME\Studio\plugins\com.wizzer.mle.studio.dwp\os\win32\x86"_ | Magic Lantern Digital Workprint Reader (Release) 

* * *

### **Build Plugins for Eclipse IDE**

This section describes how to use Eclipse to build the Magic Lantern IDE for the Android Platform. 

Each component provides an Eclipse project to facilitate building the component in Eclipse. To build a component, use the following instructions: 

  1. From the main Eclipse toolbar, select the "_File-&gt;Import..._" menu entry. This will display the _**Import**_ dialog. 
  2. Select the "_Existing Projects into Workspace_" entry found under the _General_ category. 
  3. Select the "_Next&gt;_" button in the _**Import**_ dialog. The dialog should now be displaying the "_**Import Projects"**_ page. 
  4. Select a directory to search for existing Eclipse projects. Use the the "_Browse..._" button. 
  5. The "_Projects:_" widget should now be showing you list of existing projects that are rooted in the directory specified in the above step. Select the project(s) of interest. 
  6. To wrap-up the import, select _Finish_. The project will now be added to your Eclipse Workspace. 

By default, Eclipse will build the component when the project is imported. 

* * *

### **Build Android Runtime Engine Libraries**

This section describes how to build the Android libraries for the Runtime Engine and title parts. 

The library of components that are built include 

Library | Component | Directory Location | Jar Description File 
------- | --------- | ------------------ | --------------------
**com.wizzer.mle.runtime** | Core Runtime Engine Library | _$MLE_HOME\Core\mlert\android\com.wizzer.mle.runtime_ | _mlert.jardesc_
**com.wizzer.mle.math** | Math Runtime Engine Library | _$MLE_HOME\Core\math\android\com.wizzer.mle.math_ | _mlmath.jardesc_
**com.wizzer.mle.parts** | Parts Runtime Engine Library | _$MLE_HOME\Parts\base\android\com.wizzer.mle.parts_ | _parts.jardesc_
**com.wizzer.mle.parts.actors** | Actors Runtime Engine Library | _$MLE_HOME\Parts\actors\android\com.wizzer.mle.parts.actors_ | _actors.jardesc_
**com.wizzer.mle.parts.mrefs** | Media Reference Runtime Engine Library | _$MLE_HOME\Parts\mrefs\android\com.wizzer.mle.parts.mrefs_ | _mrefs.jardesc_
**com.wizzer.mle.parts.props** | Properties Runtime Engine Library | _$MLE_HOME\Parts\props\android\com.wizzer.mle.parts.props_ | _props.jardesc_
**com.wizzer.mle.parts.roles** | Roles Runtime Engine Library | _$MLE_HOME\Parts\roles\android\com.wizzer.mle.parts.roles_ | _roles.jardesc_
**com.wizzer.mle.parts.sets** | Sets Runtime Engine Library | _$MLE_HOME\Parts\sets\android\com.wizzer.mle.parts.sets_ | _sets.jardesc_
**com.wizzer.mle.parts.stages** | Stages Runtime Engine Library | _$MLE_HOME\Parts\stages\android\com.wizzer.mle.partsstages_ | _stages.jardesc_

  
To build the Java archive, JAR, file for each component, do the following: 

  1. In Eclipse, open the _Jar Description File_ (e.g. mlmath.jardesc) for the corresponding component by double-clicking on the resource in the **Package Explorer** view. This will bring up the **"JAR Export"** wizard. 
  2. Select the _"Next&gt;"_ button which will display the **"JAR Packaging Options"** dialog page. 
  3. Deselect the _"Save the description of this JAR in the workspace"_ button. 
  4. Select the _"Finish"_ button. The corresponding component JAR will be generated and placed in _$MLE_HOME/lib/android-10_. 

* * *

### **Ant Build Environment**

This section describes how to use the Ant build scripts to build the Magic Lantern IDE for the Android Platform. 

#### Update PATH Environment Variable

Building Android outside Eclipse involves using the command line or shell. 

Make sure that the "_tools_" and "_platform-tools_" folder of the Android SDK installation directory are part of your PATH environment variable. 

#### Create Ant Build Scripts

The Eclipse project generation wizard does not create the required Apache Ant build.xml file. You can generate it from the command line. 

To create the Ant build.xml script for the following Magic Lantern projects: 

**com.wizzer.mle.math**

  * cd $MLE_HOME/Core/math/android/com.wizzer.mle.math 
  * execute "android update project --path ." 

**com.wizzer.mle.runtime**

  * cd $MLE_HOME/Core/mlert/android/com.wizzer.mle.runtime 
  * execute "android update project --path ." 

**com.wizzer.mle.parts**

  * cd $MLE_HOME/Parts/base/android/com.wizzer.mle.parts 
  * execute "android update project --path ." 
