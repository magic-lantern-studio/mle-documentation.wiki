This page describes how to use the Microsoft build tool, msbuild. Use the following:

~~~
msbuild build.msvc10.proj /t:<target>
~~~

where \<target\> is one of the supported targets listed below. For example

~~~
msbuild build.msvc10.proj /t:BuildSDK32
~~~

## Available Targets

The following targets are available:

<table>
<tr>
<th> Target </th>
<th> Components </th>
<th> Location </th>
<th> Description </th>
</tr>
<tr>
<td><b><i> BuildSDK32 </i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b> Build all the SDK components for the 32-bit platform </b></td>
</tr>
<tr>
<td><b><i>BuildStudio32</i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i> Build all the Studio components for the 32-bit platform </i></b></td>
</tr>
<tr>
<td><b><i> BuildRehearsal32 </i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i> Build all the Rehearsal Player components for the 32-bit platform </i></b></td>
</tr>
<tr>
<td><b><i> BuildBrender32 </i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i> Build all the BRender components for the 32-bit platform </i></b></td>
</tr>
<tr><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td></tr>
<tr>
<td><b><i> BuildUtil32 </i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i> Build all the util components for the 32-bit platform </i></b></td>
</tr>
<tr>
<td></td>
<td> util.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> utild.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<tr><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td></tr>
<td><b><i> BuildMath32 </i></b></td>
<td></td>
<td></td>
<td><b><i> Build all the math components for the 32-bit platform  </i></b></td>
</tr>
<tr>
<td></td>
<td> mlmath.lib </tf>
<td> "$MLE_HOME\lib\runtime\stdcall" </td>
<td> Magic Lantern 32-bit SDK (BRender Floating-point Release) </td>
</tr>
<tr>
<td></td>
<td> mlmathd.lib </td>
<td> "$MLE_HOME\lib\runtime\stdcall" </td>
<td> Magic Lantern 32-bit SDK (BRender Floating-point Debug) </td>
</tr>
<tr>
<td></td>
<td> mlfmath.lib </td>
<td> "$MLE_HOME\lib\runtime\stdcall" </td>
<td> Magic Lantern 32-bit SDK (BRender Fixed-point Release) </td>
</tr>
<tr>
<td></td>
<td> mlfmathd.lib </td>
<td> "$MLE_HOME\lib\runtime\stdcall" </td>
<td> Magic Lantern 32-bit SDK (BRender Fixed-point Debug) </td>
</tr>
<tr>
<td></td>
<td> mlmath.lib </td>
<td> "$MLE_HOME\lib\runtime\cdecl" </td>
<td> Magic Lantern 32-bit Studio (Floating-point Release) </td>
</tr>
<tr>
<td></td>
<td> mlmath.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> Magic Lantern 32-bit Studio (Floating-point Release) </td>
</tr>
<tr>
<td></td>
<td> mlmathd.lib </td>
<td> "$MLE_HOME\lib\runtime\cdecl" </td>
<td> Magic Lantern 32-bit Studio (Floating-point Debug) </td>
</tr>
<tr>
<td></td>
<td> mlmathd.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> Magic Lantern 32-bit  Studio (Floating-point Debug) </td>
</tr>
<tr>
<td></td>
<td> mlmath.dll </td>
<td> "$MLE_HOME\bin\rehearsal" </td>
<td> Magic Lantern 32-bit Studio (Floating-point Release DLL) </td>
</tr>
<tr>
<td></td>
<td> mlmath.lib </td>
<td> "$MLE_HOME\lib\rehearsal" </td>
<td> Magic Lantern 32-bit Studio (Floating-point Release DLL Symbols) </td>
</tr>
<tr>
<td></td>
<td> mlmathd.dll </td>
<td> "$MLE_HOME\bin\rehearsal" </td>
<td> Magic Lantern 32-bit Studio (Floating-point Debug DLL) </td>
</tr>
<tr>
<td></td>
<td> mlmathd.lib </td>
<td> "$MLE_HOME\lib\rehearsal" </td>
<td> Magic Lantern 32-bit Studio (Floating-point Debug DLL Symbols) </td>
</tr>
<tr>
<tr><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td></tr>
<td><b><i> BuildDwp32 </i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i> Build all the Digital Workprint components for the 32-bit platform </i></b></td>
</tr>
<tr>
<td></td>
<td> DWPBase.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP Base library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DWPBased.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP Base library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<td></td>
<td> DWPType.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP Type library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DWPTyped.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP Type library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<td></td>
<td> DWPModel.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP Model library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DWPModeld.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP Model library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<td></td>
<td> DWP.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP SDK library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DWPd.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DWP SDK library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<td></td>
<td> DWP.dll </td>
<td> "$MLE_HOME\lib\rehearsal" </td>
<td> DWP SDK library, Magic Lantern 32-bit Studio (Release DLL) </td>
</tr>
<tr>
<td></td>
<td> DWP.lib </td>
<td> "$MLE_HOME\lib\rehearsal" </td>
<td> DWP SDK library, Magic Lantern 32-bit Studio (Release DLL Symbols) </td>
</tr>
<tr>
<td></td>
<td> DWPd.dll </td>
<td> "$MLE_HOME\lib\rehearsal" </td>
<td> DWP SDK library, Magic Lantern 32-bit Studio (Debug DLL) </td>
</tr>
<tr>
<td></td>
<td> DWPd.lib </td>
<td> "$MLE_HOME\lib\rehearsal" </td>
<td> DWP SDK library, Magic Lantern 32-bit Studio (Debug DLL Symbols) </td>
</tr>
<tr>
<td></td>
<td> DWPChecker.exe </td>
<td> "$MLE_HOME\bin" </td>
<td> DWP Validation tool, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td></tr>
<tr>
<td><b><i> BuildDpp32 </i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i> Build all the Digital Playprint components for the 32-bit platform </i></b></td>
</tr>
<tr>
<td></td>
<td> DPPBase.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP Base library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DPPBased.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP Base library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<td></td>
<td> DPPType.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP Type library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DPPTyped.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP Type library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<td></td>
<td> DPPModel.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP Model library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DPPModeld.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP Model library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr>
<td></td>
<td> DPP.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP SDK library, Magic Lantern 32-bit Studio (Release) </td>
</tr>
<tr>
<td></td>
<td> DPPd.lib </td>
<td> "$MLE_HOME\lib\tools" </td>
<td> DPP SDK library, Magic Lantern 32-bit Studio (Debug) </td>
</tr>
<tr><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td><td><b><i></i></b></td></tr>
<tr>
<tr>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
<td><b><i></i></b></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildSDK32**_ | | | **Build all the SDK components for the 32-bit platform** |
| _**BuildStudio32**_ | | | **Build all the Studio components for the 32-bit platform** |
| _**BuildRehearsal32**_ | | | **Build all the Rehearsal Player components for the 32-bit platform** |
| _**BuildBrender32**_ | | | **Build all the BRender components for the 32-bit platform** |

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**BuildUtil32**_ | | | **Build all the util components for the 32-bit platform** |
| | _util.lib_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern 32-bit Studio (Release) |
| | _utild.lib_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern 32-bit Studio (Debug) |

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
_**BuildMath32**_ | | | **Build all the math components for the 32-bit platform** 
 | _mlmath.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (BRender Floating-point Release) 
 | _mlmathd.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (BRender Floating-point Debug) 
 | _mlfmath.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (BRender Fixed-point Release) 
 | _mlfmathd.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (BRender Fixed-point Debug) 
 | _mlmath.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit Studio (Floating-point Release) 
 | _mlmath.lib_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern 32-bit Studio (Floating-point Release)
 | _mlmathd.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit Studio (Floating-point Debug)
 | _mlmathd.lib_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern 32-bit  Studio (Floating-point Debug) 
 | _mlmath.dll_ | _"$MLE_HOME\bin\rehearsal"_  | Magic Lantern 32-bit Studio (Floating-point Release DLL) 
 | _mlmath.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern 32-bit Studio (Floating-point Release DLL Symbols) 
 | _mlmathd.dl*_ | _"$MLE_HOME\bin\rehearsal"_ | Magic Lantern 32-bit Studio (Floating-point Debug DLL)
 | _mlmathd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern 32-bit Studio (Floating-point Debug DLL Symbols) 

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
_**BuildDwp32**_ | | | **Build all the Digital Workprint components for the 32-bit platform** 
 | _DWPBase.lib_ | _"$MLE_HOME\lib\tools"_ | DWP Base library, Magic Lantern 32-bit Studio (Release) 
 | _DWPBased.lib_ | _"$MLE_HOME\lib\tools"_ | DWP Base library, Magic Lantern 32-bit Studio (Debug) 
 | _DWPType.lib_ | _"$MLE_HOME\lib\tools"_ | DWP Type library, Magic Lantern 32-bit Studio (Release) 
 | _DWPTyped.lib_ | _"$MLE_HOME\lib\tools"_ | DWP Type library, Magic Lantern 32-bit Studio (Debug) 
 | _DWPModel.lib_ | _"$MLE_HOME\lib\tools"_ | DWP Model library, Magic Lantern 32-bit Studio (Release) 
 | _DWPModeld.lib_ | _"$MLE_HOME\lib\tools"_ | DWP Model library, Magic Lantern 32-bit Studio (Debug) 
 | _DWP.lib_ | _"$MLE_HOME\lib\tools"_ | DWP SDK library, Magic Lantern 32-bit Studio (Release)
 | _DWPd.lib_ | _"$MLE_HOME\lib\tools"_ |DWP SDK library, Magic Lantern 32-bit Studio (Debug)
 | _DWP.dll_ | _"$MLE_HOME\bin\rehearsal"_ | DWP SDK library, Magic Lantern 32-bit Studio (Release DLL)
 | _DWP.lib_ | _"$MLE_HOME\lib\rehearsal"_ | DWP SDK library, Magic Lantern 32-bit Studio (Release DLL Symbols) 
 | _DWPd.dll_ | _"$MLE_HOME\bin\rehearsal_ | DWP SDK library, Magic Lantern 32-bit Studio (Debug DLL) 
 | _DWPd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | DWP SDK library, Magic Lantern 32-bit Studio (Debug DLL Symbols) 
 | _DWPChecker.exe_ | _"$MLE_HOME\bin"_ | DWP Validation tool, Magic Lantern 32-bit Studio (Release)
_**BuildDpp32**_ | | | **Build all the Digital Playprint library components for the 32-bit platform** 
 | _DPPBase.lib_ | _"$MLE_HOME\lib\tools"_ | DPP Base library, Magic Lantern 32-bit Studio (Release) 
 | _DPPBased.lib_ | _"$MLE_HOME\lib\tools"_ | DPP Base library, Magic Lantern 32-bit Studio (Debug) 
 | _DPPType.lib_ | _"$MLE_HOME\lib\tools"_ | DPP Type library, Magic Lantern 32-bit Studio (Release) 
 | _DPPTyped.lib_ | _"$MLE_HOME\lib\tools"_ |DPP Type library, Magic Lantern 32-bit Studio (Debug) 
 | _DPPModel.lib_ | _"$MLE_HOME\lib\tools"_ | DPP Model library, Magic Lantern 32-bit Studio (Release) 
 | _DPPModeld.lib_ | _"$MLE_HOME\lib\tools"_ | DPP Model library, Magic Lantern 32-bit Studio (Debug) 
 | _DPP.lib_ | _"$MLE_HOME\lib\tools"_ | DPP SDK library, Magic Lantern 32-bit Studio (Release)
 | _DPPd.lib_ | _"$MLE_HOME\lib\tools"_ | DPP SDK library, Magic Lantern 32-bit Studio (Debug)
_**BuildDppRuntime32**_ | | | **Build all the Digital Playprint runtime components for the 32-bit platform** 
 | _playprint.lib_ | _"$MLE_HOME\lib\tools"_  | Magic Lantern Studio (Release) 
 | _playprint.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (BRender Release)
 | _playprint.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit SDK (Other Release) 
 | _playprintd.lib_ |_"$MLE_HOME\lib\tools"_  | Magic Lantern 32-bit Studio (Debug) 
 | _playprintd.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (BRender Debug) 
 | _playprintd.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ |Magic Lantern 32-bit SDK (Other Debug) 
_**BuildDppMaster32**_ | | | **Build all the Digital Playprint mastering components for the 32-bit platform** 
 | _DPPGen.lib_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern 32-bit Studio Mastering Library (Release) 
 | _DPPGend.lib_ | _"$MLE_HOME\lib\tools"_ | Magic Lantern 32-bit Studio Mastering Library (Debug) 
 | _gentables.exe_ | _"$MLE_HOME\bin"_ | Generates the tables (source code) for the title (Release) 
 | _gengroup.exe_ | _"$MLE_HOME\bin"_ | Generates the Group chunks for the DPP (Release) 
 | _genscene.exe_ | _"$MLE_HOME\bin"_ | Generates the Scene chunks for the DPP (Release) 
 | _genmedia.exe_ | _"$MLE_HOME\bin"_ | Generates the MediaRef chunks for the DPP (Release) 
 | _gendppscript.exe_ | _"$MLE_HOME\bin"_ | Generates a TCL script for laying out the DPP (Release) 
 | _gendpp.exe_ | _"$MLE_HOME\bin"_ | Generates a DPP using the TCL script (Release) 
 | _genmakefile.exe_ | _"$MLE_HOME\bin"_ | Generates a Makefile for the title (Release)
 | _dumpgroup.exe_ | _"$MLE_HOME\bin"_ | Dump the contents of a Group chunk (Release) 
 | _dumpmedia.exe_ | _"$MLE_HOME\bin"_ | Dump the contents of a MediaRef chunk (Release) 
 | _dumpscene.exe_ | _"$MLE_HOME\bin"_ | Dump the contenst of a Scene chunk (Release) 
 | _dumpdpp.exe_ | _"$MLE_HOME\bin"_ | Dump the contents of a Digital Playprint (Release)
_**BuildRuntime32**_ | | | **Build all the runtime engine components for the 32-bit platform** 
 | _mlert.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit Runtime Engine (BRender Release) 
 | _mlert.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit Runtime Engine (Release) 
 | _mlertd.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit Runtime Engine (BRender Debug)
 | _mlertd.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit Runtime Engine (Debug)
 | _mlert.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Magic Lantern 32-bitRuntime Engine (Release DLL) 
 | _mlert.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern 32-bit Runtime Engine (Release DLL Symbols) 
 | _mlertd.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Magic Lantern 32-bit Runtime Engine (Debug DLL)
 | _mlertd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern 32-bit Runtime Engine (Debug DLL Symbols)
_**BuildATK32**_ | | | **Build all the authoring toolkit components for the 32-bit platform** 
 | _mleatk.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern 32-bit Studio ATK (Release) 
 | _mleatkd.lib_ |  _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern 32-bit Studio ATK (Debug)
_**BuildProperties32**_ | | | **Build all the props components for the 32-bit platform** 
_**BuildRehearsalSets32**_ | | | **Build all the Rehearsal Player set components for the 32-bit platform** 
 | _Mle2dSet.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Set for 2-dimensional rendering (Release Dll)
 | _Mle2dSet.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 2-dimensional rendering (Release DLL Symbols) 
 | _Mle2dSetd.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL) 
 | _Mle2dSetd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 2-dimensional rendering (Debug DLL Symbols) 
 | _Mle3dSet.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Set for 3-dimensional rendering (Release DLL)
 | _Mle3dSet.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 3-dimensional rendering (Release DLL Symbols)
 | _Mle3dSetd.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL) 
 | _Mle3dSetd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Set for 3-dimensional rendering (Debug DLL Symbols)
_**BuildBrenderSets32**_ | | | **Build all the BRender set components for the 32-bit platform** 
 | _brsets.lib_ | _"$MLE_HOME\lib\brender"_ | Magic Lantern 32-bit SDK (BRender Release) 
 | _brsetsd.lib_ | _"$MLE_HOME\lib\brender"_ | Magic Lantern 32-bit SDK (BRender Debug) 
_**BuildRehearsalRoles32**_ | | | **Build all the Rehearsal Player role components for the 32-bit platform** 
 | _ivroles.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern Studio SDK(Inventor Release) 
 | _ivrolesd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Magic Lantern Studio SDK (Inventor Debug) 
 | _Mle2dRole.dll_  | _"$MLE_HOME\bin\rehearsal"_ | Role for 2-dimensional rendering (Release DLL) 
 | _Mle2dRole.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional rendering (Release DLL Symbols) 
 | _Mle2dRoled.dll_  | _"$MLE_HOME\bin\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL)
 | _Mle2dRoled.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional rendering (Debug DLL Symbols)
 | _Mle2dImageRole.dll_  | _"$MLE_HOME\bin\rehearsal"_  | Role for 2-dimensional image (Release DLL)
 | _Mle2dImageRole.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional image (Release DLL Symbols) 
 | _Mle2dImageRoled.dll_  | _"$MLE_HOME\bin\rehearsal"_ | Role for 2-dimensional image(Debug DLL)
 | _Mle2dImageRoled.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 2-dimensional image(Debug DLL Symbols)
 | _Mle3dRole.dll_ | _"$MLE_HOME\bin\rehearsal"_ |Role for 3-dimensional rendering (Release DLL)
 | _Mle3dRole.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 3-dimensional rendering (Release DLL Symbols) 
 | _Mle3dRoled.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL)
 | _Mle3dRoled.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Role for 3-dimensional rendering (Debug DLL Symbols)
_**BuildBrenderRoles32**_ | | | **Build all the BRender role components for the 32-bit platform** 
 | _brroles.lib_ | _"$MLE_HOME\lib\brender"_ | Magic Lantern 32-bit SDK (BRender Release) 
 | _brrolesd.lib_ | _"$MLE_HOME\lib\brender"_ | Magic Lantern 32-bit SDK (BRender Debug) 
_**BuildRehearsalMediaRefs32**_ | | | **Build all the Rehearsal Player mediaref components for the 32-bit platform** 
 | _Mle2dImageMediaRef.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 2D Image MediaRef (Release DLL)
 | _Mle2dImageMediaRef.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 2D Image MediaRef (Release DLL Symbols)
 | _Mle2dImageMediaRefd.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 2D Image MediaRef (Debug DLL)
 | _Mle2dImageMediaRefd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 2D Image MediaRef (Debug DLL Symbols)
 | _Mle3dColorMapMediaRef.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Color Map MediaRef (Release DLL)
 | _Mle3dColorMapMediaRef.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Color Map MediaRef (Release DLL Symbols)
 | _Mle3dColorMapMediaRefd.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Color Map MediaRef (Debug DLL)
 | _Mle3dColorMapMediaRefd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Color Map MediaRef (Debug DLL Symbols)
 | _Mle3dModelMediaRef.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Model MediaRef (Release DLL)
 | _Mle3dModelMediaRef.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Model MediaRef (Release DLL Symbols)
 | _Mle3dModelMediaRefd.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Model MediaRef (Debug DLL)
 | _Mle3dModelMediaRefd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Model MediaRef (Debug DLL Symbols)
 | _Mle3dTextureMapMediaRef.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Texture Map MediaRef (Release DLL)
 | _Mle3dTextureMapMediaRef.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Texture Map MediaRef (Release DLL Symbols)
 | _Mle3dTextureMapMediaRefd.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL)
 | _Mle3dTextureMapMediaRefd.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Texture Map MediaRef (Debug DLL Symbols)
_**BuildBrenderMediaRefs32**_ | | | **Build all the BRender mediaref components for the 32-bit platform** 
 | _brmrefs.lib_ | _"$MLE_HOME\lib\brender"_ | Magic Lantern Studio SDK (BRender Release) 
 | _brmrefsd.lib_ | _"$MLE_HOME\lib\brender"_ | Magic Lantern Studio SDK (BRender Debug)
_**BuildRehearsalActors32**_ | | | **Build all the Rehearsal Player actor components for the 32-bit platform**
 | _MleEscapeActor.dll_  | _"$MLE_HOME\bin\rehearsal"_ | Escape Key Actor (Release DLL)
 | _MleEscapeActor.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Escape Key Actor (Release DLL Symbols)
 | _MleEscapeActord.dll_ | _"$MLE_HOME\bin\rehearsal"_  | Escape Key Actor (Debug DLL) 
 | _MleEscapeActord.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Escape Key Actor (Debug DLL Symbols) 
 | _Mle3dCameraActor.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Camera Actor (Release DLL)
 | _Mle3dCameraActor.lib_ | _"$MLE_HOME\lib\rehearsal"_ |3D Camera Actor (Release DLL Symbols)
 | _Mle3dCameraActord.dll_ | _"$MLE_HOME\bin\rehearsal"_ | 3D Camera Actor (Debug DLL)
 | _Mle3dCameraActord.lib_ | _"$MLE_HOME\lib\rehearsal"_ | 3D Camera Actor (Debug DLL Symbols) 
 | _Mle2dImageActor.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Image Actor (Release DLL)
 | _Mle2dImageActor.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Image Actor (Release DLL Symbols)
 | _Mle2dImageActord.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Image Actor (Debug DLL)
 | _Mle2dImageActord.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Image Actor (Debug DLL Symbols)
_**BuildBrenderActors32**_ | | | **Build all the BRender actor components for the 32-bit platform**
 | _actors.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (Release) 
 | _actors.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit SDK (Release) 
 | _actorsd.lib_ | _"$MLE_HOME\lib\runtime\stdcall"_ | Magic Lantern 32-bit SDK (Debug)
 | _actorsd.lib_  | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit SDK (Debug)
_**BuildRehearsalStage32**_ | | | **Build all the Rehearsal Player stage components for the 32-bit platform**
 | _MleIvStage.dll_ | _"$MLE_HOME\bin\rehearsal"_  | Inventor 32-bit Stage (Release DLL)
 | _MleIvStage.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Inventor 32-bit Stage (Release DLL Symbols)
 | _MleIvStaged.dll_ | _"$MLE_HOME\bin\rehearsal"_ | Inventor 32-bit Stage (Debug DLL)
 | _MleIvStaged.lib_ | _"$MLE_HOME\lib\rehearsal"_ | Inventor 32-bit Stage (Debug DLL Symbols)
_**BuildBrenderStage32**_ | | | **Build all the BRender stage components for the 32-bit platform** 
 | _pcstage.lib_ | _"$MLE_HOME\lib\brender"_ | A common stage library for the Win32 platform (BRender Release) 
 | _pcstaged.lib_ | _"$MLE_HOME\lib\brender"_ | A common stage library for the Win32 platform (BRender Debug) 
 | _brstage.lib_ | _"$MLE_HOME\lib\brender"_ | Magic Lantern Studio SDK (BRender Release) 
 | _brstaged.lib_ | _"$MLE_HOME\lib\brender"_ |Magic Lantern Studio SDK (Brender Debug)
_**BuildRehearsalPlayer32**_ | | | **Build all the Rehearsal Player for the 32-bit platform**
 | _player.exe_ | _"$MLE_HOME\bin\rehearsal"_ | Magic Lantern 32-bit Rehearsal Player (Release) 
_**BuildBrenderPackages32**_ | | | **Build all the BRender package components for the 32-bit platform** 
 | _pkgs.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit  SDK (Floating-point Release) 
 | _pkgsd.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit  SDK (Floating-point Debug) 
 | _fpkgs.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit  SDK(Fixed-point Release) 
 | _fpkgsd.lib_ | _"$MLE_HOME\lib\runtime\cdecl"_ | Magic Lantern 32-bit  SDK (Fixed-point Debug) 