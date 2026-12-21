This page describes the Makefile targets for building the Magic Lantern components on Linux. The Makefile is located in _$MLE_HOME/build/linux_.

To use this Makefile, change your directory to _$MLE_HOME/build/linux_ and do

`````
make -f Makefile.cmake <target>
`````

where \<target\> is a build target listed below.

>[!Note]
> These targets are being used on the Ubuntu 22.04 LTS 64-bit platform.

# Table of Contents

* [Build Environment](#build-environment)
* [Available Build Targets](#available-build-targets)
    * [Top-Level Targets](#top-level-targets)
    * [SDK Components](#sdk-components)
    * [Studio Components](#studio-components)
    * [Mastering Components](#mastering-components)
    * [Rehearsal Components](#rehearsal-components)
    * [Runtime Components](#runtime-components)
    * [Inventor Components](#inventor-components)
* Build SDK Source Code
  * [libmlutil Library](#libmlutil-library)
  * [libmlmath Library](#libmlmath-library)
  * [libmlDWP Library](#libdwp-library)
  * [libmlDPP Library](#libdpp-library)
  * [libplayprint Library](#libplayprint-library)
  * [libDPPGen Library](#libdppgen-library)
  * [gentables Application](#gentables-application)
  * [gengroup Application](#gengroup-application)
  * [genscene Application](#genscene-application)
  * [genmedia Application](#genmedia-application)
  * [genppscript Application](#genppscript-application)
  * [gendpp Application](#gendpp-application)
  * [genmakefile Application](#genmakefile-application)
  * [genant Application](#genant-application)
  * [dumpgroup Application](#dumpgroup-application)
  * [dumpscene Application](#dumpscene-application)
  * [dumpmedia Application](#dumpmedia-application)
  * [dumpdpp Application](#dumpdpp-application)
  * [libmlert Library](#libmlert-library)
  * [libmlloader Library](#libmlloader-library)
* Build Studio Source Code
  * [property Headers](#property-headers)
  * [Role Libraries](#role-libraries)
  * [Package Libraries](#package-libraries)
  * [MediaRef Libraries](#mediaref-libraries)
  * [Set Libraries](#set-libraries)
  * [Stage Libraries](#stage-libraries)
  * [Actor Libraries](#actor-libraries)
  * [libmleatk Library](#libmleatk-library)
  * [Player Application](#player-application)
* [Debug and Release Targets](#debug-and-release-targets)
* [Environment Checks](#environment-checks)

# Build Environment

Please see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform) for instructions on how to setup the Linux Build Environment used by the Makefile.

# Available Build Targets

This section documents the Magic Lantern build targets for the Linux platform.

## Top-Level Targets

These targets build every component. `all` is the default.

Target | Components | Location | Description
-- | -- | -- | --
**all** |   |   | Build the Studio and Inventor components (`studio` and `inventor`)
**clean** |   |   | Clean up all the build artifacts (`studio_clean` and `inventor_clean`)
**clobber** |   |   | Clean up all the build artifacts and remove auto-generated Makefiles (`studio_clobber` and `inventor_clobber`)
**install** |   |   | Install all the components (`studio_install` and `inventor_install`)
**uninstall** |   |   | Uninstall all the components (`inventor_uninstall` and `studio_uninstall`); everything built on the core libraries is removed first

## SDK Components

This target is used to build all of the Magic Lantern SDK components and applications.

Target | Components | Location | Description
-- | -- | -- | --
**sdk** |   |   | Build all the SDK components for the 64-bit platform
**sdk_clean** |   |   | Clean up all the SDK component build artifacts
**sdk_clobber** |   |   | Clean up all the SDK component build artifacts and remove auto-generated Makefiles
**sdk_install** |   |   | Install all the SDK components for the 64-bit platform
**sdk_uninstall** |   |   | Uninstall all the SDK components for the 64-bit platform
**sdk_components_uninstall** |   |   | Uninstall all the SDK components except the core libraries
**core_uninstall** |   |   | Uninstall the core libraries (libmlutil, libmlmath, libDWP and libDPP); the SDK uninstall targets run it last
**sdk_rehearsal** |   |   | Build all the SDK Rehearsal components for the 64-bit platform
**sdk_rehearsal_clean** |   |   | Clean up all the SDK Rehearsal component build artifacts
**sdk_rehearsal_clobber** |   |   | Clean up all the SDK Rehearsal component build artifacts and remove auto-generated Makefiles
**sdk_rehearsal_install** |   |   | Install all the SDK Rehearsal components for the 64-bit platform
**sdk_rehearsal_uninstall** |   |   | Uninstall all the SDK Rehearsal components for the 64-bit platform
**sdk_rehearsal_components_uninstall** |   |   | Uninstall all the SDK Rehearsal components except the core libraries
**sdk_runtime** |   |   | Build all the SDK Runtime components for the 64-bit platform
**sdk_runtime_clean** |   |   | Clean up all the SDK Runtime component build artifacts
**sdk_runtime_clobber** |   |   | Clean up all the SDK Runtime component build artifacts and remove auto-generated Makefiles
**sdk_runtime_install** |   |   | Install all the SDK Runtime components for the 64-bit platform
**sdk_runtime_uninstall** |   |   | Uninstall all the SDK Runtime components for the 64-bit platform
**sdk_runtime_components_uninstall** |   |   | Uninstall all the SDK Runtime components except the core libraries
**sdk_inventor** |   |   | Build all the SDK Inventor components for the 64-bit platform
**sdk_inventor_clean** |   |   | Clean up all the SDK Inventor component build artifacts
**sdk_inventor_clobber** |   |   | Clean up all the SDK Inventor component build artifacts and remove auto-generated Makefiles
**sdk_inventor_install** |   |   | Install all the SDK Inventor components for the 64-bit platform
**sdk_inventor_uninstall** |   |   | Uninstall all the SDK Inventor components for the 64-bit platform
**sdk_inventor_components_uninstall** |   |   | Uninstall all the SDK Inventor components except the core libraries

## Studio Components

This target is used to build all of the Magic Lantern Studio components and applications.

Target | Components | Location | Description
-- | -- | -- | --
**studio** |   |   | Build all the Studio components (the SDK Rehearsal and Runtime components, libmleatk and the Rehearsal Player) for the 64-bit platform
**studio_clean** |   |   | Clean up all the Studio component build artifacts
**studio_clobber** |   |   | Clean up all the Studio component build artifacts and remove auto-generated Makefiles
**studio_install** |   |   | Install all the Studio components for the 64-bit platform
**studio_uninstall** |   |   | Uninstall all the Studio components for the 64-bit platform

## Mastering Components

This target is used to build all of the Magic Lantern mastering components and applications.

Target | Components | Location | Description
-- | -- | -- | --
**master** |   |   | Build all the mastering components for the 64-bit platform
**master_clean** |   |   | Clean up all the mastering component build artifacts
**master_clobber** |   |   | Clean up all the mastering component build artifacts and remove auto-generated Makefiles
**master_install** |   |   | Install all the mastering components for the 64-bit platform
  | libDPPGen.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library(Debug)
  | libDPPGen.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio static library (Debug)
  | gentables | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | gengroup | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genscene | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genmedia | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genppscript | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | gendpp | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genmakefile | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
**master_uninstall** |   |   | Uninstall all the mastering components for the 64-bit platform

## Rehearsal Components

This target is used to build all of the Magic Lantern Rehearsal components and applications.

Target | Components | Location | Description
-- | -- | -- | --
**rehearsal** |   |   | Build all the Rehearsal components for the 64-bit platform
**rehearsal_clean** |   |   | Clean up all the Rehearsal component build artifacts
**rehearsal_clobber** |   |   | Clean up all the Rehearsal component build artifacts and remove auto-generated Makefiles
**rehearsal_install** |   |   | Install all the Rehearsal components for the 64-bit platform
**rehearsal_uninstall** |   |   | Uninstall all the Rehearsal components for the 64-bit platform

## Runtime Components

This target is used to build all of the Magic Lantern Runtime components and applications.

Target | Components | Location | Description
-- | -- | -- | --
**runtime** |   |   | Build all the Runtime components for the 64-bit platform
**runtime_clean** |   |   | Clean up all the Runtime component build artifacts
**runtime_clobber** |   |   | Clean up all the Runtime component build artifacts and remove auto-generated Makefiles
**runtime_install** |   |   | Install all the Runtime components for the 64-bit platform
**runtime_uninstall** |   |   | Uninstall all the Runtime components for the 64-bit platform

## Inventor Components

This target is used to build all of the Magic Lantern Inventor components and applications.

Target | Components | Location | Description
-- | -- | -- | --
**inventor** |   |   | Build all the Inventor components for the 64-bit platform
**inventor_clean** |   |   | Clean up all the Inventor component build artifacts
**inventor_clobber** |   |   | Clean up all the Inventor component build artifacts and remove auto-generated Makefiles
**inventor_install** |   |   | Install all the Inventor components for the 64-bit platform
**inventor_uninstall** |   |   | Uninstall all the Inventor components for the 64-bit platform

## libmlutil Library

This library provides common utility functionality employed by Magic Lantern libraries and applications.

Target | Components | Location | Description
-- | -- | -- | --
**libmlutil_stage** |   |   | Generate Makefiles for libmlutil
**libmlutil** |   |   | Build all the util components for the 64-bit platform
**libmlutil_clean** |   |   | Clean up all the util component build artifacts
**libmlutil_clobber** |   |   | Clean up all the util component build artifacts and remove auto-generated Makefiles
**libmlutil_install** |   |   | Install all the util components for the 64-bit platform
  | libmlutil.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library(Debug)
  | libmlutil.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio static library (Debug)
**libmlutil_uninstall** |   |   | Uninstall all the util components for the 64-bit platform

## libmlmath Library

This library provides math utilities used by Magic Lantern tools and titles.

Target | Components | Location | Description
-- | -- | -- | --
**libmlmath_stage** |   |   | Generate Makefiles for libmlmath
**libmlmath** |   |   | Build all the math components for the 64-bit platform
**libmlmath_clean** |   |   | Clean up all the util component build artifacts
**libmlmath_clobber** |   |   | Clean up all the util component build artifacts and remove auto-generated Makefiles
**libmlmath_install** |   |   | Install all the util components for the 64-bit platform
  | libmlmath.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libmlmath.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio static library (Debug)
**libmlmath_uninstall** |   |   | Uninstall all the math components for the 64-bit platform

## libDWP Library

This library provides functionality for processing Magic Lantern Digital Workprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDWP_stage** |   |   | Generate Makefiles for libDWP
**libDWP** |   |   | Build all the Digital Workprint components for the 64-bit platform
**libDWP_clean** |   |   | Clean up all the Digital Workprint component build artifacts
**libDWP_clobber** |   |   | Clean up all the Digital Workprint component build artifacts and remove auto-generated Makefiles
**libDWP_install** |   |   | Install all the Digital Workprint components for the 64-bit platform
  | libDWP.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libDWP.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio static library (Debug)
**libDWP_uninstall** |   |   | Uninstall all the Digital Workprint components for the 64-bit platform

## libDPP Library

This library provides functionality for processing Magic Lantern Digital Playprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDPP_stage** |   |   | Generate Makefiles for libDPP
**libDPP** |   |   | Build all the Digital Playprint components for the 64-bit platform
**libDPP_clean** |   |   | Clean up all the Digital Playprint component build artifacts
**libDPP_clobber** |   |   | Clean up all the Digital Playprint component build artifacts and remove auto-generated Makefiles
**libDPP_install** |   |   | Install all the Digital Playprint components for the 64-bit platform
  | libDPP.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libDPP.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio static library (Debug)
**libDPP_uninstall** |   |   | Uninstall all the Digital Playprint components for the 64-bit platform

## libplayprint Library

This library provides support for processing Digital Playprints by the Magic Lantern runtime engine.

Target | Components | Location | Description
-- | -- | -- | --
**libplayprint_stage** |   |   | Generate Makefiles for libplayprint
**libplayprint** |   |   | Build all the Digital Playprint runtime components for the 64-bit platform
**libplayprint_clean** |   |   | Clean up all the Digital Playprint runtime component build artifacts
**libplayprint_clobber** |   |   | Clean up all the Digital Playprint runtime component build artifacts and remove auto-generated Makefiles
**libplayprint_install** |   |   | Install all the Digital Playprint runtime components for the 64-bit platform
  | libplayprint.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio runtime engine and mastering DSO library (Debug)
  | libplayprint.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio runtime engine and mastering static library (Debug)
**libplayprint_uninstall** |   |   | Uninstall all the Digital Playprint runtime components for the 64-bit platform

## libDPPGen Library

This library provides functionality for generating Magic Lantern Digital Playprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDPPGen_stage** |   |   | Generate Makefiles for libDPPGen
**libDPPGen** |   |   | Build all the Digital Playprint components for the 64-bit platform
**libDPPGen_clean** |   |   | Clean up all the Digital Playprint component build artifacts
**libDPPGen_clobber** |   |   | Clean up all the Digital Playprint component build artifacts and remove auto-generated Makefiles
**libDPPGen_install** |   |   | Install all the Digital Playprint components for the 64-bit platform
  | libDPPGen.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio mastering DSO library (Debug)
  | libDPPGen.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio mastering static library (Debug)
**libDPPGen_uninstall** |   |   | Uninstall all the Digital Playprint components for the 64-bit platform

## gentables Application

This application is used to generate tables and source used by the Magic Lantern titles.

Target | Components | Location | Description
-- | -- | -- | --
**gentables_stage** |   |   | Generate Makefiles for gentables application
**gentables** |   |   | Build the gentables application for the 64-bit platform
**gentables_clean** |   |   | Clean up all the gentables build artifacts
**gentables_clobber** |   |   | Clean up all the gentables build artifacts and remove auto-generated Makefiles
**gentables_install** |   |   | Install the gentables application for the 64-bit platform
  | gentables | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**gentables_uninstall** |   |   | Uninstall the gentables application for the 64-bit platform

## gengroup Application

This application is used to generate group chunks used by the Magic Lantern titles.

Target | Components | Location | Description
-- | -- | -- | --
**gengroup_stage** |   |   | Generate Makefiles for gengroup application
**gengroup** |   |   | Build the gengroup application for the 64-bit platform
**gengroup_clean** |   |   | Clean up all the gengroup build artifacts
**gengroup_clobber** |   |   | Clean up all the gengroup build artifacts and remove auto-generated Makefiles
**gengroup_install** |   |   | Install the gengroup application for the 64-bit platform
  | gengroup | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**gengroup_uninstall** |   |   | Uninstall the gengroup application for the 64-bit platform

## genscene Application

This application is used to generate scene chunks used by the Magic Lantern titles.

Target | Components | Location | Description
-- | -- | -- | --
**genscene_stage** |   |   | Generate Makefiles for genscene application
**genscene** |   |   | Build the genscene application for the 64-bit platform
**genscene_clean** |   |   | Clean up all the genscene build artifacts
**genscene_clobber** |   |   | Clean up all the genscene build artifacts and remove auto-generated Makefiles
**genscene_install** |   |   | Install the genscene application for the 64-bit platform
  | genscene | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**genscene_uninstall** |   |   | Uninstall the genscene application for the 64-bit platform

## genmedia Application

This application is used to generate media reference chunks used by the Magic Lantern titles.

Target | Components | Location | Description
-- | -- | -- | --
**genmedia_stage** |   |   | Generate Makefiles for genmedia application
**genmedia** |   |   | Build the genmedia application for the 64-bit platform
**genmedia_clean** |   |   | Clean up all the genmedia build artifacts
**genmedia_clobber** |   |   | Clean up all the genmedia build artifacts and remove auto-generated Makefiles
**genmedia_install** |   |   | Install the genmedia application for the 64-bit platform
  | genmedia | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**genmedia_uninstall** |   |   | Uninstall the genmedia application for the 64-bit platform

## genppscript Application

This application is used to generate Digital Playprint scripts used by the Magic Lantern mastering tools.

Target | Components | Location | Description
-- | -- | -- | --
**genppscript_stage** |   |   | Generate Makefiles for genppscript application
**genppscript** |   |   | Build the genppscript application for the 64-bit platform
**genppscript_clean** |   |   | Clean up all the genppscript build artifacts
**genppscript_clobber** |   |   | Clean up all the genppscript build artifacts and remove auto-generated Makefiles
**genppscript_install** |   |   | Install the genppscript application for the 64-bit platform
  | genppscript | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**genppscript_uninstall** |   |   | Uninstall the genppscript application for the 64-bit platform

## gendpp Application

This application is used to generate a Magic Lantern Digital Playprint.

Target | Components | Location | Description
-- | -- | -- | --
**gendpp_stage** |   |   | Generate Makefiles for gendpp application
**gendpp** |   |   | Build the gendpp application for the 64-bit platform
**gendpp_clean** |   |   | Clean up all the gendpp build artifacts
**gendpp_clobber** |   |   | Clean up all the gendpp build artifacts and remove auto-generated Makefiles
**gendpp_install** |   |   | Install the gendpp application for the 64-bit platform
  | gendpp | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**gendpp_uninstall** |   |   | Uninstall the gendpp application for the 64-bit platform

## genmakefile Application

This application is used to generate a Makefile used by Magic Lantern Titles.

Target | Components | Location | Description
-- | -- | -- | --
**genmakefile_stage** |   |   | Generate Makefiles for genmakefile application
**genmakefile** |   |   | Build the genmakefile application for the 64-bit platform
**genmakefile_clean** |   |   | Clean up all the genmakefile build artifacts
**genmakefile_clobber** |   |   | Clean up all the genmakefile build artifacts and remove auto-generated Makefiles
**genmakefile_install** |   |   | Install the genmakefile application for the 64-bit platform
  | genmakefile | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**genmakefile_uninstall** |   |   | Uninstall the genmakefile application for the 64-bit platform

## genant Application

This application is used to generate the Apache Ant build file used for mastering a Magic Lantern title.

Target | Components | Location | Description
-- | -- | -- | --
**genant_stage** |   |   | Generate Makefiles for genant application
**genant** |   |   | Build genant application
**genant_clean** |   |   | Clean up the genant application build artifacts
**genant_clobber** |   |   | Clean up the genant application build artifacts and remove auto-generated Makefiles
**genant_install** |   |   | Install genant application
  | genant | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**genant_uninstall** |   |   | Uninstall genant application

## dumpgroup Application

This application is used to dump Group chunk files.

Target | Components | Location | Description
-- | -- | -- | --
**dumpgroup_stage** |   |   | Generate Makefiles for dumpgroup application
**dumpgroup** |   |   | Build dumpgroup application
**dumpgroup_clean** |   |   | Clean up the dumpgroup application build artifacts
**dumpgroup_clobber** |   |   | Clean up the dumpgroup application build artifacts and remove auto-generated Makefiles
**dumpgroup_install** |   |   | Install dumpgroup application
  | dumpgroup | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**dumpgroup_uninstall** |   |   | Uninstall dumpgroup application

## dumpscene Application

This application is used to dump Scene chunk files.

Target | Components | Location | Description
-- | -- | -- | --
**dumpscene_stage** |   |   | Generate Makefiles for dumpscene application
**dumpscene** |   |   | Build dumpscene application
**dumpscene_clean** |   |   | Clean up the dumpscene application build artifacts
**dumpscene_clobber** |   |   | Clean up the dumpscene application build artifacts and remove auto-generated Makefiles
**dumpscene_install** |   |   | Install dumpscene application
  | dumpscene | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**dumpscene_uninstall** |   |   | Uninstall dumpscene application

## dumpmedia Application

This application is used to dump MediaRef chunk files.

Target | Components | Location | Description
-- | -- | -- | --
**dumpmedia_stage** |   |   | Generate Makefiles for dumpmedia application
**dumpmedia** |   |   | Build dumpmedia application
**dumpmedia_clean** |   |   | Clean up the dumpmedia application build artifacts
**dumpmedia_clobber** |   |   | Clean up the dumpmedia application build artifacts and remove auto-generated Makefiles
**dumpmedia_install** |   |   | Install dumpmedia application
  | dumpmedia | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**dumpmedia_uninstall** |   |   | Uninstall dumpmedia application

## dumpdpp Application

This application is used to dump Magic Lantern Digital Playprint files.

Target | Components | Location | Description
-- | -- | -- | --
**dumpdpp_stage** |   |   | Generate Makefiles for dumpdpp application
**dumpdpp** |   |   | Build dumpdpp application
**dumpdpp_clean** |   |   | Clean up the dumpdpp application build artifacts
**dumpdpp_clobber** |   |   | Clean up the dumpdpp application build artifacts and remove auto-generated Makefiles
**dumpdpp_install** |   |   | Install dumpdpp application
  | dumpdpp | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering tool (Debug)
**dumpdpp_uninstall** |   |   | Uninstall dumpdpp application

## libmlert Library

This library provides the runtime engine for the Magic Lantern titles and tools.

Target | Components | Location | Description
-- | -- | -- | --
**libmlert_rehearsal_stage** |   |   | Generate Makefiles for libmlert libraries used for Rehearsal targets
**libmlert_rehearsal** |   |   | Build all the libmlert Rehearsal components for the 64-bit platform
**libmlert_rehearsal_clean** |   |   | Clean up all the libmlert Rehearsal component build artifacts
**libmlert_rehearsal_clobber** |   |   | Clean up all the libmlert Rehearsal component build artifacts and remove auto-generated Makefiles
**libmlert_rehearsal_install** |   |   | Install all the libmlert Rehearsal components for the 64-bit platform
  | libmlert.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libmlert.a | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio static library (Debug)
**libmlert_rehearsal_uninstall** |   |   | Uninstall all the libmlert Rehearsal components for the 64-bit platform
**libmlert_runtime_stage** |   |   | Generate Makefiles for libmlert libraries used for Runtime targets.
**libmlert_runtime** |   |   | Build all the libmlert Runtime components for the 64-bit platform
**libmlert_runtime_clean** |   |   | Clean up all the libmlert Runtime component build artifacts
**libmlert_runtime_clobber** |   |   | Clean up all the libmlert Runtime component build artifacts and remove auto-generated Makefiles
**libmlert_runtime_install** |   |   | Install all the libmlert Runtime components for the 64-bit platform
  | libmlert.so | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libmlert.a | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio static library (Debug)
**libmlert_runtime_uninstall** |   |   | Uninstall all the libmlert Runtime components for the 64-bit platform
**libmlert_inventor_stage** |   |   | Generate Makefiles for libmlert libraries used for Inventor targets.
**libmlert_inventor** |   |   | Build all the libmlert Inventor components for the 64-bit platform
**libmlert_inventor_clean** |   |   | Clean up all the libmlert Inventor component build artifacts
**libmlert_inventor_clobber** |   |   | Clean up all the libmlert Inventor component build artifacts and remove auto-generated Makefiles
**libmlert_inventor_install** |   |   | Install all the libmlert Inventor components for the 64-bit platform
  | libmlert.so | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libmlert.a | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio static library (Debug)
**libmlert_inventor_uninstall** |   |   | Uninstall all the libmlert Inventor components for the 64-bit platform
**libmlert_stage** |   |   | Generate Makefiles for all the libmlert target components
**libmlert** |   |   | Build all libmlert target components for the 64-bit platform
**libmlert_clean** |   |   | Clean up all the libmlert component build artifacts
**libmlert_clobber** |   |   | Clean up all the libmlert component build artifacts and remove auto-generated Makefiles
**libmlert_install** |   |   | Install all the libmlert target components for the 64-bit platform
**libmlert_uninstall** |   |   | Uninstall all the libmlert target components for the 64-bit platform

## libmlloader Library

This target is used to install the Magic Lantern loader libraries.

Target | Components | Location | Description
-- | -- | -- | --
**libmlloaders_rehearsal_stage** |   |   | Generate Makefiles for libmlloaders libraries used for Rehearsal target
**libmlloaders_rehearsal** |   |   | Build the libmlloader Rehearsal library for the 64-bit platform
**libmlloaders_rehearsal_clean** |   |   | Clean up all the libmlloader component build artifacts for Rehearsal target
**libmlloaders_rehearsal_clobber** |   |   | Clean up all the libmlloader component build artifacts for Rehearsal target including the auto-generated Makefiles
**libmlloaders_rehearsal_install** |   |  | Install the libmlloader Rehearsal libraries for the 64-bit platform
  | libmlloader.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libmlloader.a | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio static library (Debug)
**libmlloaders_rehearsal_uninstall** |   |   | Uninstall all the libmlloader Rehearsal components for the 64-bit platform
**libmlloaders_runtime_stage** |   |   | Generate Makefiles for libmlloaders libraries used for Runtime target
**libmlloaders_runtime** |   |   | Build the libmlloader Runtime library for the 64-bit platform
**libmlloaders_runtime_clean** |   |   | Clean up all the libmlloader component build artifacts for Runtime target
**libmlloaders_runtime_clobber** |   |   | Clean up all the libmlloader component build artifacts for Runtime target including the auto-generated Makefiles
**libmlloaders_runtime_install** |   |  | Install the libmlloader Runtime libraries for the 64-bit platform
  | libmlloader.so | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libmlloader.a | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio static library (Debug)
**libmlloaders_runtime_uninstall** |   |   | Uninstall all the libmlloader Runtime components for the 64-bit platform
**libmlloaders_inventor_stage** |   |   | Generate Makefiles for libmlloaders libraries used for Inventor target
**libmlloaders_inventor** |   |   | Build the libmlloader Inventor library for the 64-bit platform
**libmlloaders_inventor_clean** |   |   | Clean up all the libmlloader component build artifacts for Inventor target
**libmlloaders_inventor_clobber** |   |   | Clean up all the libmlloader component build artifacts for Inventor target including the auto-generated Makefiles
**libmlloaders_inventor_install** |   |  | Install the libmlloader Inventor libraries for the 64-bit platform
  | libmlloader.so | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libmlloader.a | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio static library (Debug)
**libmlloaders_inventor_uninstall** |   |   | Uninstall all the libmlloader Inventor components for the 64-bit platform
**libmlloaders_stage** |   |   | Generate Makefiles for all the libmlloader components
**libmlloaders** |   |   | Build all the libmlloader components for the 64-bit platform
**libmlloaders_clean** |   |   | Clean up all the libmlloader component build artifacts
**libmlloaders_clobber** |   |   | Clean up all the libmlloader component build artifacts and remove auto-generated Makefiles
**libmlloaders_install** |   |   | Install all the loaders for the 64-bit platform
**libmlloaders_uninstall** |   |   | Uninstall all the loader components for the 64-bit platform

## property Headers

This target is used to install the Magic Lantern property header files.

Target | Components | Location | Description
-- | -- | -- | --
**props_stage** |   |   | Generate Makefiles for the property components
**props** |   |   | Build all the property components for the 64-bit platform
**props_clean** |   |   | Clean up all the property component build artifacts
**props_clobber** |   |   | Clean up all the property component build artifacts and remove auto-generated Makefiles
**props_install** |   | $MLE_ROOT/include/mle | Install all the property components for the 64-bit platform
**props_uninstall** |   |   | Uninstall all the property components for the 64-bit platform

## Role Libraries

This target is used to install the Magic Lantern Role libraries.

Target | Components | Location | Description
-- | -- | -- | --
**roles_rehearsal_stage** |   |   | Generate Makefiles for Role libraries used for Rehearsal target
**roles_rehearsal** |   |   | Build the Role Rehearsal libraries for the 64-bit platform
**roles_rehearsal_clean** |   |   | Clean up all the Role component build artifacts for Rehearsal target
**roles_rehearsal_clobber** |   |   | Clean up all the Role component build artifacts for Rehearsal target including the auto-generated Makefiles
**roles_rehearsal_install** |   |  | Install the Role Rehearsal libraries for the 64-bit platform
  | libivroles.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libivroles.a | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio static library (Debug)
  | MleIv2dRole.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio DSO library (Debug)
  | MleIv2dRole.a | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio static library (Debug)
  | MleIv3dRole.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio DSO library (Debug)
  | MleIv3dRole.a | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio static library (Debug)
**roles_rehearsal_uninstall** |   |   | Uninstall all the Role Rehearsal components for the 64-bit platform
**roles_runtime_stage** |   |   | Generate Makefiles for Role libraries used for Runtime target
**roles_runtime** |   |   | Build the Role Runtime library for the 64-bit platform
**roles_runtime_clean** |   |   | Clean up all the Role component build artifacts for Runtime target
**roles_runtime_clobber** |   |   | Clean up all the Role component build artifacts for Runtime target including the auto-generated Makefiles
**roles_runtime_install** |   |  | Install the Role Runtime libraries for the 64-bit platform
  | libivroles.so | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libivroles.a | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio static library (Debug)
  | MleIv2dRole.so | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio DSO library (Debug)
  | MleIv2dRole.a | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio static library (Debug)
  | MleIv3dRole.so | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio DSO library (Debug)
  | MleIv3dRole.a | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Studio static library (Debug)
**roles_runtime_uninstall** |   |   | Uninstall all the Role Runtime components for the 64-bit platform
**roles_inventor_stage** |   |   | Generate Makefiles for Role libraries used for Inventor target
**roles_inventor** |   |   | Build the Role Inventor libraries for the 64-bit platform
**roles_inventor_clean** |   |   | Clean up all the Role component build artifacts for Inventor target
**roles_inventor_clobber** |   |   | Clean up all the Role component build artifacts for Inventor target including the auto-generated Makefiles
**roles_inventor_install** |   |  | Install the Role Inventor libraries for the 64-bit platform
  | libivroles.so | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio DSO library (Debug)
  | libivroles.a | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio static library (Debug)
  | MleIv2dRole.so | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio DSO library (Debug)
  | MleIv2dRole.a | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio static library (Debug)
  | MleIv3dRole.so | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio DSO library (Debug)
  | MleIv3dRole.a | "$MLE_ROOT/lib/inventor" | Magic Lantern 64-bit Studio static library (Debug)
**roles_inventor_uninstall** |   |   | Uninstall all the Role Inventor components for the 64-bit platform
**roles_stage** |   |   | Generate Makefiles for all the Role libraries
**roles** |   |   | Build all the Role components for the 64-bit platform
**roles_clean** |   |   | Clean up all the Role component build artifacts
**roles_clobber** |   |   | Clean up all the Role component build artifacts and remove auto-generated Makefiles
**roles_install** |   |   | Install all the Role components for the 64-bit platform
**roles_uninstall** |   |   | Uninstall all the Role components for the 64-bit platform

## Package Libraries

This target is used to build and install the Magic Lantern package library (Runtime target only).

Target | Components | Location | Description
-- | -- | -- | --
**packages_stage** |   |   | Generate Makefiles for the package components
**packages** |   |   | Build the package components
**packages_clean** |   |   | Clean up the the package components build artifacts
**packages_clobber** |   |   | Clean up the the package components build artifacts and remove auto-generated Makefiles
**packages_install** |   |   | Install the package components
  | libpkgsStatic.a | "$MLE_ROOT/lib/runtime" | Magic Lantern 64-bit Runtime static library (Debug)
  | package headers | "$MLE_ROOT/include/mle" | Magic Lantern package header files
**packages_uninstall** |   |   | Uninstall the package components

## MediaRef Libraries

This target is used to build and install the Magic Lantern MediaRef libraries.

Target | Components | Location | Description
-- | -- | -- | --
**mediarefs_rehearsal_stage** |   |   | Generate Makefiles for MediaRef libraries used for Rehearsal target
**mediarefs_rehearsal** |   |   | Build the MediaRef libraries for Rehearsal target
**mediarefs_rehearsal_clean** |   |   | Clean up the MediaRef libraries build artifacts for Rehearsal target
**mediarefs_rehearsal_clobber** |   |   | Clean up the MediaRef libraries build artifacts for Rehearsal target including the auto-generated Makefiles
**mediarefs_rehearsal_install** |   |   | Install the MediaRef libraries for Rehearsal target
  | *.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern MediaRef DSO modules (Debug and Release)
**mediarefs_rehearsal_uninstall** |   |   | Uninstall the MediaRef libraries for Rehearsal target
**mediarefs_runtime_stage** |   |   | Generate Makefiles for MediaRef libraries used for Runtime target
**mediarefs_runtime** |   |   | Build the MediaRef libraries for Runtime target
**mediarefs_runtime_clean** |   |   | Clean up the MediaRef libraries build artifacts for Runtime target
**mediarefs_runtime_clobber** |   |   | Clean up the MediaRef libraries build artifacts for Runtime target including the auto-generated Makefiles
**mediarefs_runtime_install** |   |   | Install the MediaRef libraries for Runtime target
  | *.so | "$MLE_ROOT/lib/runtime" | Magic Lantern MediaRef DSO modules (Debug and Release)
**mediarefs_runtime_uninstall** |   |   | Uninstall the MediaRef libraries for Runtime target
**mediarefs_inventor_stage** |   |   | Generate Makefiles for MediaRef libraries used for Inventor target
**mediarefs_inventor** |   |   | Build the MediaRef libraries for Inventor target
**mediarefs_inventor_clean** |   |   | Clean up the MediaRef libraries build artifacts for Inventor target
**mediarefs_inventor_clobber** |   |   | Clean up the MediaRef libraries build artifacts for Inventor target including the auto-generated Makefiles
**mediarefs_inventor_install** |   |   | Install the MediaRef libraries for Inventor target
  | *.so | "$MLE_ROOT/lib/inventor" | Magic Lantern MediaRef DSO modules (Debug and Release)
**mediarefs_inventor_uninstall** |   |   | Uninstall the MediaRef libraries for Inventor target
**mediarefs_stage** |   |   | Generate Makefiles for all the MediaRef libraries targets
**mediarefs** |   |   | Build all the MediaRef libraries targets
**mediarefs_clean** |   |   | Clean up all the MediaRef libraries build artifacts
**mediarefs_clobber** |   |   | Clean up all the MediaRef libraries build artifacts and remove auto-generated Makefiles
**mediarefs_install** |   |   | Install all the MediaRef libraries targets
**mediarefs_uninstall** |   |   | Uninstall all the MediaRef libraries targets

## Set Libraries

This target is used to build and install the Magic Lantern Set libraries.

Target | Components | Location | Description
-- | -- | -- | --
**sets_rehearsal_stage** |   |   | Generate Makefiles for Set libraries used for Rehearsal target
**sets_rehearsal** |   |   | Build the Set libraries for Rehearsal target
**sets_rehearsal_clean** |   |   | Clean up the Set libraries build artifacts for Rehearsal target
**sets_rehearsal_clobber** |   |   | Clean up the Set libraries build artifacts for Rehearsal target including the auto-generated Makefiles
**sets_rehearsal_install** |   |   | Install the Set libraries for Rehearsal target
  | *.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern Set DSO modules (Debug and Release)
**sets_rehearsal_uninstall** |   |   | Uninstall the Set libraries for Rehearsal target
**sets_runtime_stage** |   |   | Generate Makefiles for Set libraries used for Runtime target
**sets_runtime** |   |   | Build the Set libraries for Runtime target
**sets_runtime_clean** |   |   | Clean up the Set libraries build artifacts for Runtime target
**sets_runtime_clobber** |   |   | Clean up the Set libraries build artifacts for Runtime target including the auto-generated Makefiles
**sets_runtime_install** |   |   | Install the Set libraries for Runtime target
  | *.so | "$MLE_ROOT/lib/runtime" | Magic Lantern Set DSO modules (Debug and Release)
**sets_runtime_uninstall** |   |   | Uninstall the Set libraries for Runtime target
**sets_inventor_stage** |   |   | Generate Makefiles for Set libraries used for Inventor target
**sets_inventor** |   |   | Build the Set libraries for Inventor target
**sets_inventor_clean** |   |   | Clean up the Set libraries build artifacts for Inventor target
**sets_inventor_clobber** |   |   | Clean up the Set libraries build artifacts for Inventor target including the auto-generated Makefiles
**sets_inventor_install** |   |   | Install the Set libraries for Inventor target
  | *.so | "$MLE_ROOT/lib/inventor" | Magic Lantern Set DSO modules (Debug and Release)
**sets_inventor_uninstall** |   |   | Uninstall the Set libraries for Inventor target
**sets_stage** |   |   | Generate Makefiles for all the Set libraries targets
**sets** |   |   | Build all the Set libraries targets
**sets_clean** |   |   | Clean up all the Set libraries build artifacts
**sets_clobber** |   |   | Clean up all the Set libraries build artifacts and remove auto-generated Makefiles
**sets_install** |   |   | Install all the Set libraries targets
**sets_uninstall** |   |   | Uninstall all the Set libraries targets

## Stage Libraries

This target is used to build and install the Magic Lantern Stage libraries.

Target | Components | Location | Description
-- | -- | -- | --
**stages_rehearsal_stage** |   |   | Generate Makefiles for Stage libraries used for Rehearsal target
**stages_rehearsal** |   |   | Build the Stage libraries for Rehearsal target
**stages_rehearsal_clean** |   |   | Clean up the Stage libraries build artifacts for Rehearsal target
**stages_rehearsal_clobber** |   |   | Clean up the Stage libraries build artifacts for Rehearsal target including the auto-generated Makefiles
**stages_rehearsal_install** |   |   | Install the Stage libraries for Rehearsal target
  | *.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern Stage DSO module (MleIvStage) (Debug and Release)
**stages_rehearsal_uninstall** |   |   | Uninstall the Stage libraries for Rehearsal target
**stages_runtime_stage** |   |   | Generate Makefiles for Stage libraries used for Runtime target
**stages_runtime** |   |   | Build the Stage libraries for Runtime target
**stages_runtime_clean** |   |   | Clean up the Stage libraries build artifacts for Runtime target
**stages_runtime_clobber** |   |   | Clean up the Stage libraries build artifacts for Runtime target including the auto-generated Makefiles
**stages_runtime_install** |   |   | Install the Stage libraries for Runtime target
  | *.so | "$MLE_ROOT/lib/runtime" | Magic Lantern Stage DSO module (MleIvStage) (Debug and Release)
**stages_runtime_uninstall** |   |   | Uninstall the Stage libraries for Runtime target
**stages_inventor_stage** |   |   | Generate Makefiles for Stage libraries used for Inventor target
**stages_inventor** |   |   | Build the Stage libraries for Inventor target
**stages_inventor_clean** |   |   | Clean up the Stage libraries build artifacts for Inventor target
**stages_inventor_clobber** |   |   | Clean up the Stage libraries build artifacts for Inventor target including the auto-generated Makefiles
**stages_inventor_install** |   |   | Install the Stage libraries for Inventor target
  | *.so | "$MLE_ROOT/lib/inventor" | Magic Lantern Stage DSO module (MleIvStage) (Debug and Release)
**stages_inventor_uninstall** |   |   | Uninstall the Stage libraries for Inventor target
**stages_stage** |   |   | Generate Makefiles for all the Stage libraries targets
**stages** |   |   | Build all the Stage libraries targets
**stages_clean** |   |   | Clean up all the Stage libraries build artifacts
**stages_clobber** |   |   | Clean up all the Stage libraries build artifacts and remove auto-generated Makefiles
**stages_install** |   |   | Install all the Stage libraries targets
**stages_uninstall** |   |   | Uninstall all the Stage libraries targets

## Actor Libraries

This target is used to build and install the Magic Lantern Actor libraries.

Target | Components | Location | Description
-- | -- | -- | --
**actors_rehearsal_stage** |   |   | Generate Makefiles for Actor libraries used for Rehearsal target
**actors_rehearsal** |   |   | Build the Actor libraries for Rehearsal target
**actors_rehearsal_clean** |   |   | Clean up the Actor libraries build artifacts for Rehearsal target
**actors_rehearsal_clobber** |   |   | Clean up the Actor libraries build artifacts for Rehearsal target including the auto-generated Makefiles
**actors_rehearsal_install** |   |   | Install the Actor libraries for Rehearsal target
  | *.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern Actor DSO modules (Debug and Release)
**actors_rehearsal_uninstall** |   |   | Uninstall the Actor libraries for Rehearsal target
**actors_runtime_stage** |   |   | Generate Makefiles for Actor libraries used for Runtime target
**actors_runtime** |   |   | Build the Actor libraries for Runtime target
**actors_runtime_clean** |   |   | Clean up the Actor libraries build artifacts for Runtime target
**actors_runtime_clobber** |   |   | Clean up the Actor libraries build artifacts for Runtime target including the auto-generated Makefiles
**actors_runtime_install** |   |   | Install the Actor libraries for Runtime target
  | *.so | "$MLE_ROOT/lib/runtime" | Magic Lantern Actor DSO modules (Debug and Release)
**actors_runtime_uninstall** |   |   | Uninstall the Actor libraries for Runtime target
**actors_inventor_stage** |   |   | Generate Makefiles for Actor libraries used for Inventor target
**actors_inventor** |   |   | Build the Actor libraries for Inventor target
**actors_inventor_clean** |   |   | Clean up the Actor libraries build artifacts for Inventor target
**actors_inventor_clobber** |   |   | Clean up the Actor libraries build artifacts for Inventor target including the auto-generated Makefiles
**actors_inventor_install** |   |   | Install the Actor libraries for Inventor target
  | *.so | "$MLE_ROOT/lib/inventor" | Magic Lantern Actor DSO modules (Debug and Release)
**actors_inventor_uninstall** |   |   | Uninstall the Actor libraries for Inventor target
**actors_stage** |   |   | Generate Makefiles for all the Actor libraries targets
**actors** |   |   | Build all the Actor libraries targets
**actors_clean** |   |   | Clean up all the Actor libraries build artifacts
**actors_clobber** |   |   | Clean up all the Actor libraries build artifacts and remove auto-generated Makefiles
**actors_install** |   |   | Install all the Actor libraries targets
**actors_uninstall** |   |   | Uninstall all the Actor libraries targets

## libmleatk Library

This library provides the Magic Lantern Authoring Toolkit (ATK) (Rehearsal target only).

Target | Components | Location | Description
-- | -- | -- | --
**libmleatk_stage** |   |   | Generate Makefiles for the ATK components
**libmleatk** |   |   | Build the ATK components
**libmleatk_clean** |   |   | Clean up the the ATK components build artifacts
**libmleatk_clobber** |   |   | Clean up the the ATK components build artifacts and remove auto-generated Makefiles
**libmleatk_install** |   |   | Install the ATK components
  | libmleatk.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern 64-bit Studio DSO library (Debug)
**libmleatk_uninstall** |   |   | Uninstall the ATK components

## Player Application

This application is the Magic Lantern Rehearsal Player.

Target | Components | Location | Description
-- | -- | -- | --
**players_stage** |   |   | Generate Makefiles for the Rehearsal Player
**players** |   |   | Build the Rehearsal Player
**players_clean** |   |   | Clean up the the Rehearsal Player build artifacts
**players_clobber** |   |   | Clean up the the Rehearsal Player build artifacts and remove auto-generated Makefiles
**players_install** |   |   | Install the Rehearsal Player
  | player | "$MLE_ROOT/bin/rehearsal" | Magic Lantern 64-bit Rehearsal Player (Debug)
**players_uninstall** |   |   | Uninstall the Rehearsal Player

## Debug and Release Targets

Every component target above, except the aggregate targets (the ones that only list other targets), is built in two configurations. Each has a `_debug` and a `_release` variant that act on one configuration only. For example, for libmlutil:

Target | Description
-- | --
**libmlutil_stage_release**, **libmlutil_stage_debug** | Run CMake to generate the Release or Debug build directory (`mlutil_release` or `mlutil_debug`)
**libmlutil_release**, **libmlutil_debug** | Build one configuration
**libmlutil_clean_release**, **libmlutil_clean_debug** | Clean one configuration
**libmlutil_clobber_release**, **libmlutil_clobber_debug** | Remove the build directory of one configuration
**libmlutil_install_release**, **libmlutil_install_debug** | Install one configuration
**libmlutil_uninstall_release**, **libmlutil_uninstall_debug** | Uninstall one configuration, using the `install_manifest.txt` of its build directory

The target without a suffix (such as **libmlutil**) does both configurations. Debug libraries are installed with a `d` postfix; programs are not, so the Debug and Release builds of a program install to the same file.

## Environment Checks

The targets below are used by the other targets and can also be run by themselves.

Target | Description
-- | --
**check_MLE_HOME** | Fail if the MLE_HOME environment variable is not set
**check_MLE_ROOT** | Fail if the MLE_ROOT environment variable is not set
**check_MLE_WORKPRINTS** | Fail if the MLE_WORKPRINTS environment variable is not set
**check_env** | Run the three checks above and print the environment that is used
