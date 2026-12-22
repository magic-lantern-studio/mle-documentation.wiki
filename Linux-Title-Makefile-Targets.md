This page describes the Makefile targets for building the Magic Lantern example titles on Linux. The Makefile is located in _$MLE_HOME/build/linux_ and is named _Makefile.titles_.

To use this Makefile, change your directory to _$MLE_HOME/build/linux_ and do

`````
make -f Makefile.titles <target>
`````

where \<target\> is a build target listed below.

>[!Note]
> The Magic Lantern SDK must already be built and installed in $MLE_ROOT (see [Linux Makefile Targets](Linux-Makefile-Targets)). The titles are built against the installed SDK, and `$MLE_ROOT/lib/rehearsal`, `$MLE_ROOT/lib/runtime` and the other library folders must be on the library path (for example `LD_LIBRARY_PATH`) to run them.

# Table of Contents

* [Build Environment](#build-environment)
* [Top-Level Targets](#top-level-targets)
* [Debug and Release Targets](#debug-and-release-targets)
* Titles
    * [helloWorld](#helloworld)
    * [helloWorldProgram](#helloworldprogram)
    * [helloCube](#hellocube)
    * [helloCubeProgram](#hellocubeprogram)
    * [mtea](#mtea)
    * [mteaRuntime](#mtearuntime)
    * [null](#null)
* [Environment Checks](#environment-checks)

# Build Environment

The environment variables MLE_HOME, MLE_ROOT and MLE_WORKPRINTS must be set (the **check_env** target verifies them). Please see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform) for instructions on how to setup the Linux Build Environment.

# Top-Level Targets

Target | Components | Location | Description
-- | -- | -- | --
**all** |   |   | Build all the titles (`titles`); this is the default target
**titles** |   |   | Build all the titles: helloCube, helloCubeProgram, mtea, mteaRuntime, helloWorld, helloWorldProgram and null
**titles_clean** |   |   | Clean up the build artifacts of all the titles
**titles_install** |   |   | Install all the titles
**titles_uninstall** |   |   | Uninstall all the titles
**clean** |   |   | Same as `titles_clean`
**install** |   |   | Same as `titles_install`
**uninstall** |   |   | Same as `titles_uninstall`

Note that there is no `titles_clobber` or `clobber` target; use the `<title>_clobber` target of each title.

# Debug and Release Targets

Each title target below builds two configurations. Every one of them has `_release` and `_debug` variants for each action (`_stage`, the build itself, `_clean`, `_clobber`, `_install` and `_uninstall`), which act on one configuration only. For example, for helloWorld:

Target | Description
-- | --
**helloWorld_stage_release**, **helloWorld_stage_debug** | Run CMake to generate the Release or Debug build directory
**helloWorld_release**, **helloWorld_debug** | Build one configuration
**helloWorld_clean_release**, **helloWorld_clean_debug** | Clean one configuration
**helloWorld_clobber_release**, **helloWorld_clobber_debug** | Remove the build directory of one configuration
**helloWorld_install_release**, **helloWorld_install_debug** | Install one configuration
**helloWorld_uninstall_release**, **helloWorld_uninstall_debug** | Uninstall one configuration, using the `install_manifest.txt` of its build directory

The target without a suffix does both configurations. Programs have no Debug postfix, so the Debug and Release builds install to the same file; **Makefile.titles** sets `CMAKE_INSTALL_ALWAYS` so that every file is installed each time.

# Titles

## helloWorld

This target builds the HelloWorld title libraries (the LabelWidget actor and role, with their headers).

CMake build directories: `$MLE_HOME/Titles/helloWorld/rehearsal/build/linux/LabelWidget_{release,debug}`

Target | Components | Location | Description
-- | -- | -- | --
**helloWorld_stage** |   |   | Run CMake to generate the build directories for the HelloWorld title libraries
**helloWorld** |   |   | Build the HelloWorld title libraries (Release and Debug)
**helloWorld_clean** |   |   | Clean up the build artifacts of the HelloWorld title libraries
**helloWorld_clobber** |   |   | Remove the build directories of the HelloWorld title libraries
**helloWorld_install** |   |   | Install the HelloWorld title libraries (building them first if needed)
  | libLabelWidget* modules | "$MLE_ROOT/lib/rehearsal" | Magic Lantern HelloWorld DSO modules (LabelWidgetActor, LabelWidgetRole)
**helloWorld_uninstall** |   |   | Uninstall the HelloWorld title libraries, using the install manifest of each build directory

## helloWorldProgram

This target builds the HelloWorld title program, which plays the "Hello World!" title.

CMake build directories: `$MLE_HOME/Titles/helloWorld/rehearsal/build/linux/HelloWorld_{release,debug}`

Target | Components | Location | Description
-- | -- | -- | --
**helloWorldProgram_stage** |   |   | Run CMake to generate the build directories for the HelloWorld program
**helloWorldProgram** |   |   | Build the HelloWorld program (Release and Debug)
**helloWorldProgram_clean** |   |   | Clean up the build artifacts of the HelloWorld program
**helloWorldProgram_clobber** |   |   | Remove the build directories of the HelloWorld program
**helloWorldProgram_install** |   |   | Install the HelloWorld program (building them first if needed)
  | helloWorld | "$MLE_ROOT/bin/rehearsal" | Magic Lantern HelloWorld Rehearsal program
**helloWorldProgram_uninstall** |   |   | Uninstall the HelloWorld program, using the install manifest of each build directory

## helloCube

This target builds the HelloCube title libraries (the cube actor, role, set and stage).

CMake build directories: `$MLE_HOME/Titles/helloCube/rehearsal/build/{helloCube_release,helloCube_debug}`

Target | Components | Location | Description
-- | -- | -- | --
**helloCube_stage** |   |   | Run CMake to generate the build directories for the HelloCube title libraries
**helloCube** |   |   | Build the HelloCube title libraries (Release and Debug)
**helloCube_clean** |   |   | Clean up the build artifacts of the HelloCube title libraries
**helloCube_clobber** |   |   | Remove the build directories of the HelloCube title libraries
**helloCube_install** |   |   | Install the HelloCube title libraries (building them first if needed)
  | CubeActor, CubeRole, CubeSet, CubeStage | "$MLE_ROOT/lib/rehearsal" | Magic Lantern HelloCube DSO modules
**helloCube_uninstall** |   |   | Uninstall the HelloCube title libraries, using the install manifest of each build directory

## helloCubeProgram

This target builds the HelloCube program, which plays the HelloCube title and is linked with the modules that helloCube installs.

Building this target first runs `helloCube_install_release` or `helloCube_install_debug`, to match the configuration.

CMake build directories: `$MLE_HOME/Titles/helloCube/rehearsal/build/linux/HelloCube_{release,debug}`

Target | Components | Location | Description
-- | -- | -- | --
**helloCubeProgram_stage** |   |   | Run CMake to generate the build directories for the HelloCube program
**helloCubeProgram** |   |   | Build the HelloCube program (Release and Debug)
**helloCubeProgram_clean** |   |   | Clean up the build artifacts of the HelloCube program
**helloCubeProgram_clobber** |   |   | Remove the build directories of the HelloCube program
**helloCubeProgram_install** |   |   | Install the HelloCube program (building them first if needed)
  | helloCube | "$MLE_ROOT/bin/rehearsal" | Magic Lantern HelloCube Rehearsal program
**helloCubeProgram_uninstall** |   |   | Uninstall the HelloCube program, using the install manifest of each build directory

## mtea

This target builds the mtea title, which displays a moving teapot; this installs the SpinnerActor module and its workprints.

CMake build directories: `$MLE_HOME/Titles/mtea/build/{mtea_release,mtea_debug}`

Target | Components | Location | Description
-- | -- | -- | --
**mtea_stage** |   |   | Run CMake to generate the build directories for the mtea title components
**mtea** |   |   | Build the mtea title components (Release and Debug)
**mtea_clean** |   |   | Clean up the build artifacts of the mtea title components
**mtea_clobber** |   |   | Remove the build directories of the mtea title components
**mtea_install** |   |   | Install the mtea title components (building them first if needed)
  | SpinnerActor.so | "$MLE_ROOT/lib/rehearsal" | Magic Lantern SpinnerActor DSO module; the header goes to $MLE_ROOT/include/mle and the workprints to $MLE_ROOT/include/Titles/mtea/src
**mtea_uninstall** |   |   | Uninstall the mtea title components, using the install manifest of each build directory

## mteaRuntime

This target builds the mtea Runtime title, mastered from its Digital Workprint; it needs the SpinnerActor workprints that mtea installs.

Building this target first runs `mtea_install_release` or `mtea_install_debug`, to match the configuration.

CMake build directories: `$MLE_HOME/Titles/mtea/{mteaRuntime_release,mteaRuntime_debug}`

Target | Components | Location | Description
-- | -- | -- | --
**mteaRuntime_stage** |   |   | Run CMake to generate the build directories for the mtea Runtime title
**mteaRuntime** |   |   | Build the mtea Runtime title (Release and Debug)
**mteaRuntime_clean** |   |   | Clean up the build artifacts of the mtea Runtime title
**mteaRuntime_clobber** |   |   | Remove the build directories of the mtea Runtime title
**mteaRuntime_install** |   |   | Install the mtea Runtime title (building them first if needed)
  | mtea, mtea.dpp | "$MLE_ROOT/bin/runtime" | Magic Lantern mtea Runtime program and its Digital Playprint
**mteaRuntime_uninstall** |   |   | Uninstall the mtea Runtime title, using the install manifest of each build directory

## null

This target builds the Null Runtime title, which displays an empty window.

CMake build directories: `$MLE_HOME/Titles/null/linux/{null_release,null_debug}`

Target | Components | Location | Description
-- | -- | -- | --
**null_stage** |   |   | Run CMake to generate the build directories for the Null Runtime title
**null** |   |   | Build the Null Runtime title (Release and Debug)
**null_clean** |   |   | Clean up the build artifacts of the Null Runtime title
**null_clobber** |   |   | Remove the build directories of the Null Runtime title
**null_install** |   |   | Install the Null Runtime title (building them first if needed)
  | null, null.dpp | "$MLE_ROOT/bin/runtime" | Magic Lantern Null Runtime program and its Digital Playprint
**null_uninstall** |   |   | Uninstall the Null Runtime title, using the install manifest of each build directory

# Environment Checks

Target | Description
-- | --
**check_MLE_HOME** | Fail if the MLE_HOME environment variable is not set
**check_MLE_ROOT** | Fail if the MLE_ROOT environment variable is not set
**check_MLE_WORKPRINTS** | Fail if the MLE_WORKPRINTS environment variable is not set
**check_env** | Run the three checks above and print the environment that is used
