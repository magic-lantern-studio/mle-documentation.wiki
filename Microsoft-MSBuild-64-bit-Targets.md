This page describes how to use the Microsoft build tool, **msbuild**.

# Table of Contents

* [Dependencies](#dependencies)
* [Build Instructions](#build-instructions)
* [Available Build Targets](#available-build-targets)
  * [Top Level Targets](#top-level-targets)
  * [util Libraries](#util-libraries)
  * [math Libraries](#math-libraries)
  * [Digital Workprint Libraries](#digital-workprint-dwp-libraries)
  * [Digital Playprint Libraries](#digital-playprint-dpp-libraries)
  * [playprint Libraries](#playprint-libraries)
  * [Mastering Applications](#mastering-applications)
  * [Runtime Engine Libraries](#runtime-engine-libraries)
  * [Authoring Toolkit Libraries](#authoring-toolkit-libraries)
  * [property Headers](#property-headers)
  * [Set Libraries](#set-libraries)
  * [Role Libraries](#role-libraries)
  * [Media Reference Libraries](#media-reference-libraries)
  * [Actor Libraries](#actor-libraries)
  * [Stage Libraries](#stage-libraries)
  * [Player Applications](#player-applications)

# Dependencies

See [SDK Build Environment using Microsoft MSBuild](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-MSBuild) for information on setting up the build environment.

# Build Instructions

Use the following command to build Magic Lantern components:

~~~
msbuild build.msvc17.proj /p:Action={Clean|Build|Rebuild} /t:<target>
~~~

where *\<target\>* is one of the supported targets listed below. For example

~~~
msbuild build.msvc17.proj /t:BuildSDK64
~~~

>[!Note]
> You can also specify the build configuration with /p:Configuration="Release;Debug" option.

# Available Build Targets

The following build targets are available:

## Top Level Targets

These targets are used to build the SDK, Studio and Rehearsal Player components.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
_**Build64**_ | | | **Build all the Magic Lantern components for the 64-bit platform**
_**BuildSDK64**_ | | | **Build all the SDK components for the 64-bit platform**
_**BuildRehearsal64**_ | | | **Build all the Rehearsal Player components for the 64-bit platform**
_**BuildStudio64**_ | | | **Build all the Studio components for the 64-bit platform**

## util Libraries

These targets will build the corresponding mlutil components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildUtil64**_ | | | **Build all the util components for the 64-bit platform** |
| | _mlutil.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Utility Library for rehearsal target (Release) |
| | _mlutild.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Utility Library for rehearsal target (Debug) |
| | _mlutil.lib_ | _"%MLE_ROOT%\lib64\tools"_ | Magic Lantern 64-bit Utility Library for tools target (Release) |
| | _mlutild.lib_ | _"%MLE_ROOT%\lib64\tools"_ | Magic Lantern 64-bit Utility Library for tools target (Debug) |
| | _mlutil.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern 64-bit Utility Library for runtime target (Release) |
| | _mlutild.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern 64-bit Utility Library for runtime target (Debug) |

* Debug **mlutil_wix_package.msi** - _"%MLE_HOME%\Core\util\win32\build\msvc17\mlutil_wix_package\bin\x64\Debug\en-US"_
* Release **mlutil_wix_package.msi** - _"%MLE_HOME%\Core\util\win32\build\msvc17\mlutil_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildUtil64
~~~~~

## math Libraries

These targets will build the corresponding mlmath components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildMath64**_ | | | **Build all the math components for the 64-bit platform** |
| | _mlmath.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit Math Library for runtime target (BRender Floating-point Release) |
| | _mlmathd.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit Math Library for runtime target (BRender Floating-point Debug) |
| | _mlfmath.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit Math Library for runtime target (BRender Fixed-point Release) |
| | _mlfmathd.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit Math Library for runtime target (BRender Fixed-point Debug) |
| | _mlmath.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern 64-bit Math Library for runtime target (Floating-point Release) |
| | _mlmathd.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern 64-bit Math Library for runtime target (Floating-point Debug) |
| | _mlmath.lib_ | _"%MLE_ROOT%\lib64\tools"_ | Magic Lantern 64-bit Math Library for tools target (Floating-point Release) |
| | _mlmathd.lib_ | _"%MLE_ROOT%\lib64\tools"_ | Magic Lantern 64-bit Math Library for tools target (Floating-point Debug) |
| | _mlmath.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Magic Lantern 64-bit Math Library for rehearsal target (Floating-point Release DLL) |
| | _mlmath.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Math Library for rehearsal target (Floating-point Release DLL Symbols) |
| | _mlmathd.dl_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Magic Lantern 64-bit Math Library for rehearsal target (Floating-point Debug DLL) |
| | _mlmathd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Math Library for rehearsal target (Floating-point Debug DLL Symbols) |

* Debug **mlmath_wix_package.msi** - _"%MLE_HOME%\Core\math\win32\build\msvc17\mlmath_wix_package\bin\x64\Debug\en-US"_
* Release **mlmath_wix_package.msi** - _"%MLE_HOME%\Core\math\win32\build\msvc17\mlmath_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildMath64
~~~~~

## Digital Workprint (DWP) Libraries

These targets will build the corresponding dwp components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildDwp64**_ | | | **Build all the Digital Workprint components for the 64-bit platform** |
| | _DWPBase.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DWP Base library, Magic Lantern 64-bit Studio (Release) |
| | _DWPBased.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DWP Base library, Magic Lantern 64-bit Studio (Debug) |
| | _DWPType.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DWP Type library, Magic Lantern 64-bit Studio (Release) |
| | _DWPTyped.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DWP Type library, Magic Lantern 64-bit Studio (Debug) |
| | _DWPModel.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DWP Model library, Magic Lantern 64-bit Studio (Release) |
| | _DWPModeld.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DWP Model library, Magic Lantern 64-bit Studio (Debug) |
| | _DWP.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DWP SDK library, Magic Lantern 64-bit Studio (Release) |
| | _DWPd.lib_ | _"%MLE_ROOT%\lib64\tools"_ |DWP SDK library, Magic Lantern 64-bit Studio (Debug) |
| | _DWP.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | DWP SDK library, Magic Lantern 64-bit Studio (Release DLL) |
| | _DWP.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | DWP SDK library, Magic Lantern 64-bit Studio (Release DLL Symbols) |
| | _DWPd.dll_ | _"%MLE_ROOT%\bin64\rehearsal_ | DWP SDK library, Magic Lantern 64-bit Studio (Debug DLL) |
| | _DWPd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | DWP SDK library, Magic Lantern 64-bit Studio (Debug DLL Symbols) |
| | _DWPChecker.exe_ | _"%MLE_ROOT%\bin64"_ | DWP Validation tool, Magic Lantern 64-bit Studio (Release) |

* Debug **dwp_wix_package.msi** - _"%MLE_HOME%\DigitalWorkprint\lib\win32\build\msvc17\dwp_wix_package\bin\x64\Debug\en-US"_
* Release **dwp_wix_package.msi** - _"%MLE_HOME%\DigitalWorkprint\lib\win32\build\msvc17\dwp_wix_package\bin\x64\Release\en-US"_
* Debug **dwp_dso_wix_package.msi** - _"%MLE_HOME%\DigitalWorkprint\lib\win32\build\msvc17\dwp_dso_wix_package\bin\x64\Debug\en-US"_
* Release **dwp_dso_wix_package.msi** - _"%MLE_HOME%\DigitalWorkprint\lib\win32\build\msvc17\dwp_dso_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildDwp64
~~~~~

## Digital Playprint (DPP) Libraries

These targets will build the corresponding dpp components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildDpp64**_ | | | **Build all the Digital Playprint library components for the 64-bit platform** |
| | _DPPBase.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DPP Base library, Magic Lantern 64-bit Studio (Release) |
| | _DPPBased.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DPP Base library, Magic Lantern 64-bit Studio (Debug) |
| | _DPPType.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DPP Type library, Magic Lantern 64-bit Studio (Release) |
| | _DPPTyped.lib_ | _"%MLE_ROOT%\lib64\tools"_ |DPP Type library, Magic Lantern 64-bit Studio (Debug) |
| | _DPPModel.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DPP Model library, Magic Lantern 64-bit Studio (Release) |
| | _DPPModeld.lib_ | _"%MLE_ROOT%\lib64\tools"_ | DPP Model library, Magic Lantern 64-bit Studio (Debug) |
| | _DPP.lib_ | _"%MLE_ROOT\lib64%\tools"_ | DPP SDK library, Magic Lantern 64-bit Studio (Release) |
| | _DPPd.lib_ | _"%MLE_ROOT\lib64%\tools"_ | DPP SDK library, Magic Lantern 64-bit Studio (Debug) |

* Debug **dpp_wix_package.msi** - _"%MLE_HOME%\DigitalPlayprint\lib\win32\build\msvc17\dpp_wix_package\bin\x64\Debug\en-US"_
* Release **dpp_wix_package.msi** - _"%MLE_HOME%\DigitalPlayprint\lib\win32\build\msvc17\dpp_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildDpp64
~~~~~

## playprint Libraries

These targets will build the corresponding mastering runtime components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildDppRuntime64**_ | | | **Build all the Digital Playprint runtime components for the 64-bit platform** |
| | _playprint.lib_ | _"%MLE_ROOT%\lib64\tools"_ | Magic Lantern Studio (Release) |
| | _playprint.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit SDK (BRender Release - not used) |
| | _playprint.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern 64-bit SDK (Other Release) |
| | _playprintd.lib_ |_"%MLE_ROOT%\lib64\tools"_ | Magic Lantern 64-bit Studio (Debug) |
| | _playprintd.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit SDK (BRender Debug - not used) |
| | _playprintd.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ |Magic Lantern 64-bit SDK (Other Debug) |

* Debug **playprint_wix_package.msi** - _"%MLE_HOME%\DigitalPlayprint\runtime\win32\build\msvc17\playprint_wix_package\bin\x64\Debug\en-US"_
* Release **playprint_wix_package.msi** - _"%MLE_HOME%\DigitalPlayprint\runtime\win32\build\msvc17\playprint_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildDppRuntime64
~~~~~

## Mastering Applications

These targets will build the corresponding mastering tools components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildDppMaster64**_ | | | **Build all the Digital Playprint mastering components for the 64-bit platform** |
| | _DPPGen.lib_ | _"%MLE_ROOT%\lib64\tools"_ | Magic Lantern 64-bit Studio Mastering Library (Release) |
| | _DPPGend.lib_ | _"%MLE_ROOT%\lib64\tools"_ | Magic Lantern 64-bit Studio Mastering Library (Debug) |
| | _gentables.exe_ | _"%MLE_ROOT%\bin64"_ | Generates the tables (source code) for the title (Release) |
| | _gengroup.exe_ | _"%MLE_ROOT%\bin64"_ | Generates the Group chunks for the DPP (Release) |
| | _genscene.exe_ | _"%MLE_ROOT%\bin64"_ | Generates the Scene chunks for the DPP (Release) |
| | _genmedia.exe_ | _"%MLE_ROOT%\bin64"_ | Generates the MediaRef chunks for the DPP (Release) |
| | _gendppscript.exe_ | _"%MLE_ROOT%\bin64"_ | Generates a TCL script for laying out the DPP (Release) |
| | _gendpp.exe_ | _"%MLE_ROOT%\bin64"_ | Generates a DPP using the TCL script (Release) |
| | _genmakefile.exe_ | _"%MLE_ROOT%\bin64"_ | Generates a Makefile for the title (Release) |
| | _dumpgroup.exe_ | _"%MLE_ROOT%\bin64"_ | Dump the contents of a Group chunk (Release) |
| | _dumpmedia.exe_ | _"%MLE_ROOT%\bin64"_ | Dump the contents of a MediaRef chunk (Release) |
| | _dumpscene.exe_ | _"%MLE_ROOT%\bin64"_ | Dump the contenst of a Scene chunk (Release) |
| | _dumpdpp.exe_ | _"%MLE_ROOT%\bin64"_ | Dump the contents of a Digital Playprint (Release) |

* Debug **master_wix_package.msi** - _"%MLE_HOME%\DigitalPlayprint\master\win32\build\msvc17\master_wix_package\bin\x64\Debug\en-US"_
* Release **master_wix_package.msi** - _"%MLE_HOME%\DigitalPlayprint\master\win32\build\msvc17\master_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildDppMaster64
~~~~~

## Runtime Engine Libraries

These targets will build the corresponding runtime engine components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildRuntime64**_ | | | **Build all the runtime engine components for the 64-bit platform** |
| | _mlert.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit Runtime Engine (BRender Release) |
| | _mlert.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern 64-bit Runtime Engine (Release) |
| | _mlertd.lib_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern 64-bit Runtime Engine (BRender Debug) |
| | _mlertd.lib_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern 64-bit Runtime Engine (Debug) |
| | _mlert.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Magic Lantern 64-bitRuntime Engine (Release DLL) |
| | _mlert.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Runtime Engine (Release DLL Symbols) |
| | _mlertd.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Magic Lantern 64-bit Runtime Engine (Debug DLL) |
| | _mlertd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Runtime Engine (Debug DLL Symbols) |

* Debug **mlert_wix_package.msi** - _"%MLE_HOME%\Core\mlert\win32\build\msvc17\mlert_wix_package\bin\x64\Debug\en-US"_
* Release **mlert_wix_package.msi** - _"%MLE_HOME%\Core\mlert\win32\build\msvc17\mlert_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildRuntime64
~~~~~

## Authoring Toolkit Libraries

These targets will build the corresponding authoring toolkit components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildATK64**_ | | | **Build all the authoring toolkit components for the 64-bit platform** |
| | _mleatk.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Studio ATK (Release) |
| | _mleatkd.lib_ |  _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern 64-bit Studio ATK (Debug) |

* Debug **mleatk_wix_package.msi** - _"%MLE_HOME%\ATK\win32\build\msvc17\mleatk_wix_package\bin\x64\Debug\en-US"_
* Release **mleatk_wix_package.msi** - _"%MLE_HOME%\ATK\win32\build\msvc17\mleatk_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildATK64
~~~~~

## Property Headers

These targets will build the corresponding property components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildProperties64**_ | | | **Build all the props components for the 64-bit platform** |

* Debug **props_wix_package.msi** - _"%MLE_HOME%\Parts\props\win32\build\msvc17\props_wix_package\bin\x64\Debug\en-US"_
* Release **props_wix_package.msi** - _"%MLE_HOME%\Parts\props\win32\build\msvc17\props_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildProperties64
~~~~~

## Set Libraries

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildRehearsalSets64**_ | | | **Build all the Rehearsal Player set components for the 64-bit platform** |
| | _Mle2dSet.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Set for 2-dimensional rendering (Release Dll) |
| | _Mle2dSet.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Set for 2-dimensional rendering (Release DLL Symbols) |
| | _Mle2dSetd.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL) |
| | _Mle2dSetd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL Symbols) |
| | _Mle3dSet.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Set for 3-dimensional rendering (Release DLL) |
| | _Mle3dSet.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Set for 3-dimensional rendering (Release DLL Symbols) |
| | _Mle3dSetd.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL) |
| | _Mle3dSetd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL Symbols) |

## Role Libraries

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildRehearsalRoles64**_ | | | **Build all the Rehearsal Player role components for the 64-bit platform** |
| | _ivroles.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern Studio SDK (Inventor Release) |
| | _ivrolesd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern Studio SDK (Inventor Debug) |
| | _Mle2dRole.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Role for 2-dimensional rendering (Release DLL) |
| | _Mle2dRole.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Role for 2-dimensional rendering (Release DLL Symbols) |
| | _Mle2dRoled.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL) |
| | _Mle2dRoled.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL Symbols) |
| | _Mle2dImageRole.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Role for 2-dimensional image (Release DLL) |
| | _Mle2dImageRole.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Role for 2-dimensional image (Release DLL Symbols) |
| | _Mle2dImageRoled.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Role for 2-dimensional image (Debug DLL) |
| | _Mle2dImageRoled.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Role for 2-dimensional image (Debug DLL Symbols) |
| | _Mle3dRole.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ |Role for 3-dimensional rendering (Release DLL) |
| | _Mle3dRole.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Role for 3-dimensional rendering (Release DLL Symbols) |
| | _Mle3dRoled.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL) |
| | _Mle3dRoled.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL Symbols) |

## Media Reference Libraries

These targets will build the corresponding media refernce components and MSI packages.

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildRehearsalMediaRefs64**_ | | | **Build all the Rehearsal Player mediaref components for the 64-bit platform** |
| | _Mle2dImageMediaRef.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 2D Image MediaRef (Release DLL) |
| | _Mle2dImageMediaRef.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 2D Image MediaRef (Release DLL Symbols) |
| | _Mle2dImageMediaRefd.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 2D Image MediaRef (Debug DLL) |
| | _Mle2dImageMediaRefd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 2D Image MediaRef (Debug DLL Symbols) |
| | _Mle3dColorMapMediaRef.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Color Map MediaRef (Release DLL) |
| | _Mle3dColorMapMediaRef.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 3D Color Map MediaRef (Release DLL Symbols) |
| | _Mle3dColorMapMediaRefd.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Color Map MediaRef (Debug DLL) |
| | _Mle3dColorMapMediaRefd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 3D Color Map MediaRef (Debug DLL Symbols) |
| | _Mle3dModelMediaRef.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Model MediaRef (Release DLL) |
| | _Mle3dModelMediaRef.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 3D Model MediaRef (Release DLL Symbols) |
| | _Mle3dModelMediaRefd.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Model MediaRef (Debug DLL) |
| | _Mle3dModelMediaRefd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 3D Model MediaRef (Debug DLL Symbols) |
| | _Mle3dTextureMapMediaRef.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Texture Map MediaRef (Release DLL) |
| | _Mle3dTextureMapMediaRef.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 3D Texture Map MediaRef (Release DLL Symbols) |
| | _Mle3dTextureMapMediaRefd.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL) |
| | _Mle3dTextureMapMediaRefd.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL Symbols) |

* Debug **mediaref_wix_package.msi** - _"%MLE_HOME%\Parts\mediaref\rehearsal\build\msvc17\mediaref_wix_package\bin\x64\Debug\en-US"_
* Release **mediaref_wix_package.msi** - _"%MLE_HOME%\Parts\mediaref\rehearsal\build\msvc17\mediaref_wix_package\bin\x64\Release\en-US"_

~~~~~
msbuild build.msvc17.proj /p:Action=Build /t:BuildRehearsalMediaRefs64
~~~~~

## Actor Libraries

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildRehearsalActors64**_ | | | **Build all the Rehearsal Player actor components for the 64-bit platform** |
| | _MleEscapeActor.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Escape Key Actor (Release DLL) |
| | _MleEscapeActor.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Escape Key Actor (Release DLL Symbols) |
| | _MleEscapeActord.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Escape Key Actor (Debug DLL) |
| | _MleEscapeActord.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Escape Key Actor (Debug DLL Symbols) |
| | _Mle3dCameraActor.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Camera Actor (Release DLL) |
| | _Mle3dCameraActor.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ |3D Camera Actor (Release DLL Symbols) |
| | _Mle3dCameraActord.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | 3D Camera Actor (Debug DLL) |
| | _Mle3dCameraActord.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | 3D Camera Actor (Debug DLL Symbols) |
| | _Mle2dImageActor.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Image Actor (Release DLL) |
| | _Mle2dImageActor.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Image Actor (Release DLL Symbols) |
| | _Mle2dImageActord.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Image Actor (Debug DLL) |
| | _Mle2dImageActord.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Image Actor (Debug DLL Symbols) |

## Stage Libraries

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildRehearsalStage64**_ | | | **Build all the Rehearsal Player stage components for the 64-bit platform** |
| | _MleIvStage.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Inventor 64-bit Stage (Release DLL) |
| | _MleIvStage.lib_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Inventor 64-bit Stage (Release DLL Symbols) |
| | _MleIvStaged.dll_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Inventor 64-bit Stage (Debug DLL) |
| | _MleIvStaged.lib_ | _"%MLE_ROOT%\lib64rehearsal"_ | Inventor 64-bit Stage (Debug DLL Symbols) |

## Player Applications

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildRehearsalPlayer64**_ | | | **Build all the Rehearsal Player for the 64-bit platform** |
| | _player.exe_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Magic Lantern 64-bit Rehearsal Player (Release) |