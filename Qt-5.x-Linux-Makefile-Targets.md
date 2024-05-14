This page describes the Makefile targets for building the Magic Lantern Qt components on Linux. The **Makefile.qt** is located in _$MLE_HOME/build/linux_.

To use this Makefile, change your directory to _$MLE_HOME/build/linux_ and do

`````
make -f Makefile.qt <target>
`````

where \<target\> is a build target listed below.

> :information_source: **Note**:
> These targets are being used on the Ubuntu 22.04 LTS 64-bit platform.

# Table of Contents

* [Mastering Components](#mastering-components)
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
* [libmlert Library](#libmlert-library)
* [property Headers](#property-headers)

# Available Build Targets

The following build targets are available:

## Mastering Components

This target is used to build all of the Magic Lantern mastering components and applications.

Target | Components | Location | Description
-- | -- | -- | --
**master** |   |   | Build all the mastering components for the 64-bit platform
**master_clean** |   |   | Clean up all the mastering component build artifacts
**master_install** |   |   | Install all the mastering components for the 64-bit platform
  | libDPPGen.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library(Debug)
  | gentables | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | gengroup | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genscene | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genmedia | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genppscript | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | gendpp | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genmakefile | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | dumpgroup | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | dumpscene | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | dumpmedia | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | dumpdpp | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
**master_uninstall** |   |   | Uninstall all the mastering components for the 64-bit platform

## libmlutil Library

This library provides common utility functionality employed by Magic Lantern libraries and applications.

Target | Components | Location | Description
-- | -- | -- | --
**libmlutil_stage** |   |   | Generate Makefiles for libmlutil
**libmlutil** |   |   | Build all the util components for the 64-bit platform
**libmlutil_clean** |   |   | Clean up all the util component build artifacts
**libmlutil_install** |   |   | Install all the util components for the 64-bit platform
  | libmlutil.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library(Debug)
**libmlutil_uninstall** |   |   | Uninstall all the util components for the 64-bit platform

## libmlmath Library

This library provides math utilities used by Magic Lantern tools and titles.

Target | Components | Location | Description
-- | -- | -- | --
**libmlmath_stage** |   |   | Generate Makefiles for libmlmath
**libmlmath** |   |   | Build all the math components for the 64-bit platform
**libmlmlmath_clean** |   |   | Clean up all the util component build artifacts
**libmlmath_install** |   |   | Install all the util components for the 64-bit platform
  | libmlmath.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library (Debug)
**libmlmath_uninstall** |   |   | Uninstall all the math components for the 64-bit platform

## libDWP Library

This library provides functionality for processing Magic Lantern Digital Workprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDWP_stage** |   |   | Generate Makefiles for libDWP
**libDWP** |   |   | Build all the Digital Workprint components for the 64-bit platform
**libDWP_clean** |   |   | Clean up all the Digital Workprint component build artifacts
**libDWP_install** |   |   | Install all the Digital Workprint components for the 64-bit platform
  | libDWP.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library (Debug)
**libDWP_uninstall** |   |   | Uninstall all the Digital Workprint components for the 64-bit platform

## libDPP Library

This library provides functionality for processing Magic Lantern Digital Playprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDPP_stage** |   |   | Generate Makefiles for libDPP
**libDPP** |   |   | Build all the Digital Playprint components for the 64-bit platform
**libDPP_clean** |   |   | Clean up all the Digital Playprint component build artifacts
**libDPP_install** |   |   | Install all the Digital Playprint components for the 64-bit platform
  | libDPP.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio DSO library (Debug)
**libDPP_uninstall** |   |   | Uninstall all the Digital Playprint components for the 64-bit platform