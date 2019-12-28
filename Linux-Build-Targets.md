This page encapsulates the build targets for the Linux platform. The top-level Makefile for Linux can be found in the directory, _$MLE_HOME/build/linux_.

# Table of Contents
  * [Make Instructions](#make-instructions)
  * [Available Makefile Targets](#available-makefile-targets)
    * [Targets for the utility library](#targets-for-the-utility-library)
    * [Targets for the math library](#targets-for-the-math-library)
    * [Targets for the Digital Workprint library](#targets-for-the-digital-workprint-library)
    * [Targets for the Digital Playprint library](#targets-for-the-digital-playprint-library)
    * [Targets for the Playprint library](#targets-for-the-playprint-library)

-----
# Make Instructions

Use the following:

~~~~
make <target>
~~~~

where \<target\> is one of the supported targets listed below. For example

~~~~
make sdk_install
~~~~

-----
# Available Makefile Targets

The following targets are available:

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**sdk**_ | | | **Build all the SDK components for the Linux platform** |
| _**studio**_ | | | **Build all the Studio components for the Linux platform** |
| _**master**_ | | | **Build all the Mastering components for the Linux platform** |
| _**rehearsal**_ | | | **Build all the Rehearsal Player components for the Linux platform** |

## Targets for the utility library

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libmlutil**_ | libmlutil.so, libmlutil.a | $MLE_HOME/Core/util/linux/build/libmlutil/.libs | **Build the libmlutil.so library** |
| _**libmlutil_clean**_ | | | **Clean the libmlutil artifacts from the build** |
| _**libmlutil_install**_ | libmlutil.so, libmlutil.a | $MLE_ROOT/lib | **Install the libmlutil.so library into $MLE_ROOT** |
| _**libmlutil_uninstall**_ | | | **Uninstall the libmlutil.so library from $MLE_ROOT** |

## Targets for the math library

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libmlmath**_ | libmlmath.so, libmlmath.a | $MLE_HOME/Core/math/linux/libmlmath/libmlmath/.libs | **Build the libmlmath.so library** |
| _**libmlmath_clean**_ | | | **Clean the libmlmath artifacts from the build** |
| _**libmlmath_install**_ | libmlmath.so, libmlmath.a | $MLE_ROOT/lib | **Install the libmlmath.so library into $MLE_ROOT** |
| _**libmlmath_uninstall**_ | | | **Uninstall the libmlmath.so library from $MLE_ROOT** |

## Targets for the Digital Workprint library

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libDWP**_ | libDWP.so, libDWP.a | $MLE_HOME/DigitalWorkprint/lib/linux/libDWP/.libs | **Build the libDWP.so library** |
| | DWPChecker | $MLE_HOME/DigitalWorkprint/lib/linux/DwpChecker | |
| _**libDWP_clean**_ | | | **Clean the libDWP artifacts from the build** |
| _**libDWP_install**_ | libDWP.so, libDWP.a | $MLE_ROOT/lib | **Install the libDWP.so library into $MLE_ROOT** |
| | DWPChecker | $MLE_ROOT/bin | |
| _**libDWP_uninstall**_ | | | **Uninstall the libDWP.so library from $MLE_ROOT** |

## Targets for the Digital Playprint library

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libDPP**_ | libDPP.so, libDPP.a | $MLE_HOME/DigitalPlayprint/lib/linux/libDPP/.libs | **Build the libDPP.so library** |
| _**libDPP_clean**_ | | | **Clean the libDPP artifacts from the build** |
| _**libDPP_install**_ | libDPP.so, libDPP.a | $MLE_ROOT/lib | **Install the libDPP.so library into $MLE_ROOT** |
| _**libDPP_uninstall**_ | | | **Uninstall the libDPP.so library from $MLE_ROOT** |

## Targets for the Playprint library

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libplayprint**_ | libplayprint.so, libplayprint.a | $MLE_HOME/DigitalPlayprint/runtime/linux/libplayprint/.libs | **Build the libplayprint.so library** |
| _**libplayprint_clean**_ | | | **Clean the libplayprint artifacts from the build** |
| _**libplayprint_install**_ | libplayprint.so, libplayprint.a | $MLE_ROOT/lib | **Install the libplayprint.so library into $MLE_ROOT** |
| _**libplayprint_uninstall**_ | | | **Uninstall the libplayprint.so library from $MLE_ROOT** |