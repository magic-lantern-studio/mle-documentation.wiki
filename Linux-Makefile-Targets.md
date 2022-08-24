This page describes the Makefile targets for building the Magic Lantern components on Linux.

> :information_source: **Note**
> These targets have only been tested on the Ubuntu 18.04 LTS 64-bit platform

# Available Build Targets

The following build targets are available:

## libmlutil Library

Provides common utility functionality employed by Magic Lantern libraries and applications.

Target | Components | Location | Description
-- | -- | -- | --
**libmlutil_stage** |   |   | Generate Makefiles for libmlutil
**libmlutil** |   |   | Build all the util components for the 64-bit platform
**libmlutil_clean** |   |   | Clean up all the util component build artifacts
**libmlutil_install** |   |   | Install all the util components for the 64-bit platform
  | libmlutil.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
  | libmlutil.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
**libmlutil_uninstall** |   |   | Uninstall all the util components for the 64-bit platform

## libmlmath Library

Provides math utilities used by Magic Lantern tools and titles.

Target | Components | Location | Description
-- | -- | -- | --
**libmlmath_stage** |   |   | Generate Makefiles for libmlmath
**libmlmath** |   |   | Build all the math components for the 64-bit platform
**libmlmlmath_clean** |   |   | Clean up all the util component build artifacts
**libmlmath_install** |   |   | Install all the util components for the 64-bit platform
  | libmlmath.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
  | libmlmath.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
**libmlmath_uninstall** |   |   | Uninstall all the math components for the 64-bit platform

## libDWP Library

Provides functionality for processing Magic Lantern Digital Workprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDWP_stage** |   |   | Generate Makefiles for libDWP
**libDWP** |   |   | Build all the Digital Workprint components for the 64-bit platform
**libDWP_clean** |   |   | Clean up all the Digital Workprint component build artifacts
**libDWP_install** |   |   | Install all the Digital Workprint components for the 64-bit platform
  | libDWP.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
  | libDWP.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
**libDWP_uninstall** |   |   | Uninstall all the Digital Workprint components for the 64-bit platform

## libDPP Library

Provides functionality for processing Magic Lantern Digital Playprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDPP_stage** |   |   | Generate Makefiles for libDPP
**libDPP** |   |   | Build all the Digital Playprint components for the 64-bit platform
**libDPP_clean** |   |   | Clean up all the Digital Playprint component build artifacts
**libDPP_install** |   |   | Install all the Digital Playprint components for the 64-bit platform
  | libDPP.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
  | libDPP.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
**libDPP_uninstall** |   |   | Uninstall all the Digital Playprint components for the 64-bit platform

## libplayprint Library

Provides support for processing Digital Playprints by the Magic Lantern runtime engine.

Target | Components | Location | Description
-- | -- | -- | --
**libplayprint_stage** |   |   | Generate Makefiles for libplayprint
**libplayprint** |   |   | Build all the Digital Playprint runtime components for the 64-bit platform
**libplayprint_clean** |   |   | Clean up all the Digital Playprint runtime component build artifacts
**libplayprint_install** |   |   | Install all the Digital Playprint runtime components for the 64-bit platform
  | libplayprint.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
  | libplayprint.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
**libplayprint_uninstall** |   |   | Uninstall all the Digital Playprint runtime components for the 64-bit platform

## libDPPGen Library

Provides functionality for generating Magic Lantern Digital Playprints.

Target | Components | Location | Description
-- | -- | -- | --
**libDPPGen_stage** |   |   | Generate Makefiles for libDPPGen
**libDPPGen** |   |   | Build all the Digital Playprint components for the 64-bit platform
**libDPPGen_clean** |   |   | Clean up all the Digital Playprint component build artifacts
**libDPPGen_install** |   |   | Install all the Digital Playprint components for the 64-bit platform
  | libDPPGen.so | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
  | libDPPGen.a | "$MLE_ROOT/lib" | Magic Lantern 64-bit Studio (Debug)
**libDPPGen_uninstall** |   |   | Uninstall all the Digital Playprint components for the 64-bit platform
