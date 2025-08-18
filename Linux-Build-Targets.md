This page encapsulates the build targets for the Linux platform. The top-level Makefile for Linux can be found in the directory, _$MLE_HOME/build/linux_.

# Table of Contents
  * [Make Instructions](#make-instructions)
  * [Available Makefile Targets](#available-makefile-targets)
    * [Targets for the utility components](#targets-for-the-utility-components)
    * [Targets for the math components](#targets-for-the-math-components)
    * [Targets for the Digital Workprint components](#targets-for-the-digital-workprint-components)
    * [Targets for the Digital Playprint components](#targets-for-the-digital-playprint-components)
    * [Targets for the Playprint components](#targets-for-the-playprint-components)
    * [Targets for the Mastering components](#targets-for-the-mastering-components)
      * [DPPGen Library Targets](#dppgen-library-targets)
      * [gentables Targets](#gentables-targets)
      * [gengroup Targets](#gengroup-targets)
      * [genscene Targets](#genscene-targets)
      * [genmedia Targets](#genmedia-targets)
      * [genmakefile Targets](#genmakefile-targets)
      * [genppscript Targets](#genppscript-targets)
      * [gendpp Targets](#gendpp-targets)
      * [dumpgroup Targets](#dumpgroup-targets)
      * [dumpscene Targets](#dumpscene-targets)
      * [dumpmedia Targets](#dumpmedia-targets)
      * [dumpdpp Targets](#dumpdpp-targets)
    * [Targets for the Runtime Engine components](#targets-for-the-runtime-engine-components)
      * [rehearsal Targets](#rehearsal-targets)
      * [runtime Targets](#runtime-targets)
      * [inventor Targets](#inventor-targets)
    * [Targets for the Title components](#targets-for-the-title-components)
      * [role Targets](#role-targets)
      * [mediaref Targets](#mediaref-targets)
      * [set Targets](#set-targets)
      * [stage Targets](stage-targets)
      * [actor Targets](#actor-targets)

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

## Targets for the utility components

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libmlutil**_ | libmlutil.so, libmlutil.a | $MLE_HOME/Core/util/linux/build/libmlutil/.libs | **Build the libmlutil.so library** |
| _**libmlutil_clean**_ | | | **Clean the libmlutil artifacts from the build** |
| _**libmlutil_install**_ | libmlutil.so, libmlutil.a | $MLE_ROOT/lib | **Install the libmlutil.so library into $MLE_ROOT** |
| _**libmlutil_uninstall**_ | | | **Uninstall the libmlutil.so library from $MLE_ROOT** |

## Targets for the math components

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libmlmath**_ | libmlmath.so, libmlmath.a | $MLE_HOME/Core/math/linux/libmlmath/libmlmath/.libs | **Build the libmlmath.so library** |
| _**libmlmath_clean**_ | | | **Clean the libmlmath artifacts from the build** |
| _**libmlmath_install**_ | libmlmath.so, libmlmath.a | $MLE_ROOT/lib | **Install the libmlmath.so library into $MLE_ROOT** |
| _**libmlmath_uninstall**_ | | | **Uninstall the libmlmath.so library from $MLE_ROOT** |

## Targets for the Digital Workprint components

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libDWP**_ | libDWP.so, libDWP.a | $MLE_HOME/DigitalWorkprint/lib/linux/libDWP/.libs | **Build the libDWP.so library** |
| | DWPChecker | $MLE_HOME/DigitalWorkprint/lib/linux/DwpChecker | |
| _**libDWP_clean**_ | | | **Clean the libDWP artifacts from the build** |
| _**libDWP_install**_ | libDWP.so, libDWP.a | $MLE_ROOT/lib | **Install the libDWP.so library into $MLE_ROOT** |
| | DWPChecker | $MLE_ROOT/bin | |
| _**libDWP_uninstall**_ | | | **Uninstall the libDWP.so library from $MLE_ROOT** |

## Targets for the Digital Playprint components

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libDPP**_ | libDPP.so, libDPP.a | $MLE_HOME/DigitalPlayprint/lib/linux/libDPP/.libs | **Build the libDPP.so library** |
| _**libDPP_clean**_ | | | **Clean the libDPP artifacts from the build** |
| _**libDPP_install**_ | libDPP.so, libDPP.a | $MLE_ROOT/lib | **Install the libDPP.so library into $MLE_ROOT** |
| _**libDPP_uninstall**_ | | | **Uninstall the libDPP.so library from $MLE_ROOT** |

## Targets for the Playprint components

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libplayprint**_ | libplayprint.so, libplayprint.a | $MLE_HOME/DigitalPlayprint/runtime/linux/libplayprint/.libs | **Build the libplayprint.so library** |
| _**libplayprint_clean**_ | | | **Clean the libplayprint artifacts from the build** |
| _**libplayprint_install**_ | libplayprint.so, libplayprint.a | $MLE_ROOT/lib | **Install the libplayprint.so library into $MLE_ROOT** |
| _**libplayprint_uninstall**_ | | | **Uninstall the libplayprint.so library from $MLE_ROOT** |

## Targets for the Mastering components

### DPPGen Library Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libDPPGen**_ | libDPPGen.so, libDPPGen.a | $MLE_HOME/DigitalPlayprint/master/linux/libDPPGen/libDPPGen/.libs | **Build the libDPPGen.so library** |
| _**libDPPGen_clean**_ | | | **Clean the libDPPGen artifacts from the build** |
| _**libDPPGen_install**_ | libDPPGen.so, libDPPGen.a | $MLE_ROOT/lib | **Install the libDPPGen.so library into $MLE_ROOT** |
| _**libDPPGen_uninstall**_ | | | **Uninstall the libDPPGen.so library from $MLE_ROOT** |

### gentables Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**gentables**_ | gentables | $MLE_HOME/DigitalPlayprint/master/linux/gentables/src | **Build the gentables mastering tool** |
| _**gentables_clean**_ | | | **Clean the gentables artifacts from the build** |
| _**gentables_install**_ | gentables | $MLE_ROOT/bin | **Install the gentables mastering tool into $MLE_ROOT** |
| _**gentables_uninstall**_ | | | **Uninstall the gentables mastering tool from $MLE_ROOT** |

### gengroup Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**gengroup**_ | gengroup | $MLE_HOME/DigitalPlayprint/master/linux/gengroup/src | **Build the gengroup mastering tool** |
| _**gengroup_clean**_ | | | **Clean the gengroup artifacts from the build** |
| _**gengroup_install**_ | gengroup | $MLE_ROOT/bin | **Install the gengroup mastering tool into $MLE_ROOT** |
| _**gengroup_uninstall**_ | | | **Uninstall the gengroup mastering tool from $MLE_ROOT** |

### genscene Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**genscene**_ | genscene | $MLE_HOME/DigitalPlayprint/master/linux/genscene/src | **Build the genscene mastering tool** |
| _**genscene_clean**_ | | | **Clean the genscene artifacts from the build** |
| _**genscene_install**_ | genscene | $MLE_ROOT/bin | **Install the genscene mastering tool into $MLE_ROOT** |
| _**genscene_uninstall**_ | | | **Uninstall the genscene mastering tool from $MLE_ROOT** |

### genmedia Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**genmedia**_ | genmedia | $MLE_HOME/DigitalPlayprint/master/linux/genmedia/src | **Build the genmedia mastering tool** |
| _**genmedia_clean**_ | | | **Clean the genmedia artifacts from the build** |
| _**genmedia_install**_ | genmedia | $MLE_ROOT/bin | **Install the genmedia mastering tool into $MLE_ROOT** |
| _**genmedia_uninstall**_ | | | **Uninstall the genmedia mastering tool from $MLE_ROOT** |

### genmakefile Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**genmakefile**_ | genmakefile | $MLE_HOME/DigitalPlayprint/master/linux/genmakefile/src | **Build the genmakefile mastering tool** |
| _**genmakefile_clean**_ | | | **Clean the genmakefile artifacts from the build** |
| _**genmakefile_install**_ | genmedia | $MLE_ROOT/bin | **Install the genmakefile mastering tool into $MLE_ROOT** |
| _**genmakefile_uninstall**_ | | | **Uninstall the genmakefile mastering tool from $MLE_ROOT** |

### genppscript Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**genppscript**_ | genppscript | $MLE_HOME/DigitalPlayprint/master/linux/genppscript/src | **Build the genmedia mastering tool** |
| _**genppscript_clean**_ | | | **Clean the genppscript artifacts from the build** |
| _**genppscript_install**_ | genppscript | $MLE_ROOT/bin | **Install the genppscript mastering tool into $MLE_ROOT** |
| _**genppscript_uninstall**_ | | | **Uninstall the genppscript mastering tool from $MLE_ROOT** |

### gendpp Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**gendpp**_ | gendpp | $MLE_HOME/DigitalPlayprint/master/linux/gendpp/src | **Build the gendpp mastering tool** |
| _**gendpp_clean**_ | | | **Clean the gendpp artifacts from the build** |
| _**gendpp_install**_ | gendpp | $MLE_ROOT/bin | **Install the gendpp mastering tool into $MLE_ROOT** |
| _**gendpp_uninstall**_ | | | **Uninstall the genmedia mastering tool from $MLE_ROOT** |

### dumpgroup Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**dumpgroup**_ | dumpgroup | $MLE_HOME/DigitalPlayprint/master/linux/dumpgroup/src | **Build the dumpgroup mastering tool** |
| _**dumpgroup_clean**_ | | | **Clean the dumpgroup artifacts from the build** |
| _**dumpgroup_install**_ | dumpgroup | $MLE_ROOT/bin | **Install the dumpgroup mastering tool into $MLE_ROOT** |
| _**dumpgroup_uninstall**_ | | | **Uninstall the dumpgroup mastering tool from $MLE_ROOT** |

### dumpscene Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**dumpscene**_ | dumpscene | $MLE_HOME/DigitalPlayprint/master/linux/dumpscene/src | **Build the dumpscene mastering tool** |
| _**dumpscene_clean**_ | | | **Clean the dumpscene artifacts from the build** |
| _**dumpscene_install**_ | dumpscene | $MLE_ROOT/bin | **Install the dumpscene mastering tool into $MLE_ROOT** |
| _**dumpscene_uninstall**_ | | | **Uninstall the dumpscene mastering tool from $MLE_ROOT** |

### dumpmedia Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**dumpmedia**_ | dumpmedia | $MLE_HOME/DigitalPlayprint/master/linux/dumpmedia/src | **Build the dumpmedia mastering tool** |
| _**dumpmedia_clean**_ | | | **Clean the dumpmedia artifacts from the build** |
| _**dumpmedia_install**_ | dumpmedia | $MLE_ROOT/bin | **Install the dumpmedia mastering tool into $MLE_ROOT** |
| _**dumpmedia_uninstall**_ | | | **Uninstall the dumpmedia mastering tool from $MLE_ROOT** |

### dumpdpp Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**dumpdpp**_ | dumpdpp | $MLE_HOME/DigitalPlayprint/master/linux/dumpdpp/src | **Build the dumpdpp mastering tool** |
| _**dumpdpp_clean**_ | | | **Clean the dumpdpp artifacts from the build** |
| _**dumpdpp_install**_ | dumpdpp | $MLE_ROOT/bin | **Install the dumpdpp mastering tool into $MLE_ROOT** |
| _**dumpdpp_uninstall**_ | | | **Uninstall the dumpdpp mastering tool from $MLE_ROOT** |

## Targets for the Runtime Engine components

Currently there is a single Makefile target for building the Magic Lantern Runtime Engine for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

### rehearsal Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libmlert**_ | libmlert.so, libmlert.a | $MLE_HOME/Core/mlert/linux/rehearsal/libmlert/.libs | **Build the libmlert library** |
| _**libmlert_clean**_ | | | **Clean the libmlert artifacts from the build** |
| _**libmlert_install**_ | libmlert.so, libmlert.a | $MLE_ROOT/lib/rehearsal | **Install the libmlert library into $MLE_ROOT** |
| _**libmlert_uninstall**_ | | | **Uninstall the libmlert library from $MLE_ROOT** |

### runtime Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libmlert**_ | libmlert.so, libmlert.a | $MLE_HOME/Core/mlert/linux/runtime/libmlert/.libs | **Build the libmlert library** |
| _**libmlert_clean**_ | | | **Clean the libmlert artifacts from the build** |
| _**libmlert_install**_ | libmlert.so, libmlert.a | $MLE_ROOT/lib/runtime | **Install the libmlert library into $MLE_ROOT** |
| _**libmlert_uninstall**_ | | | **Uninstall the libmlert library from $MLE_ROOT** |

### inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**libmlert**_ | libmlert.so, libmlert.a | $MLE_HOME/Core/mlert/linux/inventor/libmlert/.libs | **Build the libmlert library** |
| _**libmlert_clean**_ | | | **Clean the libmlert artifacts from the build** |
| _**libmlert_install**_ | libmlert.so, libmlert.a | $MLE_ROOT/lib/inventor | **Install the libmlert library into $MLE_ROOT** |
| _**libmlert_uninstall**_ | | | **Uninstall the libmlert library from $MLE_ROOT** |

## Targets for the Title components

### role Targets

Currently there is a single Makefile target for building the Magic Lantern roles for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

#### inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**roles**_ | libivroles.so, libivroles.a | $MLE_HOME/Parts/roles/inventor/build/linux/ivroles/.libs | **Build the libivroles library** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/MleIv2dRole/inventor/.libs | **Build the Mle2dRole library** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/MleIv2dImageRole/inventor/.libs | **Build the Mle2dImageRole library** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_HOME/Parts/roles/inventor/build/linux/MleIv3dRole/inventor/.libs | **Build the Mle3dRole library** |
| _**roles_clean**_ | | | **Clean the libroles artifacts from the build** |
| _**roles_install**_ | libivroles.so, libivroles.a | $MLE_ROOT/lib | **Install the libivroles library into $MLE_ROOT** |
| | Mle2dRole.so, Mle2dRole.a | $MLE_ROOT/lib/inventor | **Install the Mle2dRole library into $MLE_ROOT** |
| | Mle2dImageRole.so, Mle2dImageRole.a | $MLE_ROOT/lib/inventor | **Install the Mle2dImageRole library into $MLE_ROOT** |
| | Mle3dRole.so, Mle3dRole.a | $MLE_ROOT/lib/inventor | **Install the Mle3dRole library into $MLE_ROOT** |
| _**roles_uninstall**_ | | | **Uninstall the libivroles library from $MLE_ROOT** |

### mediaref Targets

Currently there is a single Makefile target for building the Magic Lantern roles for multiple Magic Lantern mastering targets: _rehearsal_, _inventor_, and _runtime_.

#### inventor Targets

| Target | Components | Location | Description |
| ---------- | ---------- | ---------- | ---------- |
| _**mediarefs**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle2dImageMediaref/.libs | **Build the Mle2dImageMediaref library** |
| | Mle3dColorMapMediaref.so, Mle3dColorMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle3dColorMapMediaref/.libs | **Build the Mle3dColorMapMediaref library** |
| | Mle3dModelMediaref.so, Mle3dModelMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle3dModelMediaref/.libs | **Build the Mle3dModelMediaref library** |
| | Mle3dTextureMapMediaref.so, Mle3dTextureMapMediaref.a | $MLE_HOME/Parts/mediaref/inventor/build/linux/ivmref-inventor/Mle3dTextureMapMediaref/.libs | **Build the Mle3dTextureMapMediaref library** |
| _**mediarefs_clean**_ | | | **Clean the mediaref artifacts from the build** |
| _**mediarefs_install**_ | Mle2dImageMediaref.so, Mle2dImageMediaref.a | $MLE_ROOT/lib/inventor | **Install the Mle2dImageMediaref library into $MLE_ROOT** |
| | Mle3dColorMapMediaRef.so, Mle3dColorMapMeiaRef.a | $MLE_ROOT/lib/inventor | **Install the Mle3dColorMapMediaref library into $MLE_ROOT** |
| | Mle3dModel.so, Mle3dModel.a | $MLE_ROOT/lib/inventor | **Install the Mle3dModel library into $MLE_ROOT** |
| | Mle3dTextureMapMediaRef.so, Mle3dTextureMapMeiaRef.a | $MLE_ROOT/lib/inventor | **Install the Mle3dTextureMapMediaref library into $MLE_ROOT** |

| _**mediarefs_uninstall**_ | | | **Uninstall the mediaref libraries from $MLE_ROOT** |

### set Targets

### stage Targets

### actor Targets
