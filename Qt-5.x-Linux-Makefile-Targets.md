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
  | libDPPGen.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio static library (Debug)
  | gentables | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | gengroup | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genscene | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genmedia | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genppscript | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | gendpp | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
  | genmakefile | "$MLE_ROOT/bin" | Magic Lantern 64-bit Studio mastering application (Debug)
**master_uninstall** |   |   | Uninstall all the mastering components for the 64-bit platform
