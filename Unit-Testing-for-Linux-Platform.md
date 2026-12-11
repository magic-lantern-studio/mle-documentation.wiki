This page discusses how to set up Google Test, and build and run the unit tests of the Magic Lantern code targeting the Linux platform. The unit tests are Google Test programs, built with CMake and run with ctest; the Makefile _Makefile.tests_ builds and runs them all.

The sections marked **[Deprecated]** describe the earlier autotools and Eclipse projects of the tests, which have been replaced by the CMake projects.

# Table of Contents
* [Dependencies](#dependencies)
* [Setting up Google Test](#setting-up-google-test)
  * [Installing Google Test with apt](#installing-google-test-with-apt)
  * [Building Google Test from Source](#building-google-test-from-source)
* [Building and Running All the Unit Tests](#building-and-running-all-the-unit-tests)
* [Executing libmlutil Tests](#executing-libmlutil-tests)
* [Executing libmlmath Tests](#executing-libmlmath-tests)
* [Executing libmlert Tests](#executing-libmlert-tests)
* [Executing libDWP Tests](#executing-libdwp-tests)
* [Executing libDPP Tests](#executing-libdpp-tests)
* [Executing ATK Tests](#executing-atk-tests)
* [Executing Loaders Tests](#executing-loaders-tests)
* [Executing Parts Tests](#executing-parts-tests)
* [Executing Rehearsal Player Tests](#executing-rehearsal-player-tests)
* [Executing Titles Tests](#executing-titles-tests)
* [Google Test Resources](#google-test-resources)
* [Using Google Test with Qt](#using-google-test-with-qt)

# Dependencies

The unit tests are built on Ubuntu 24.04 LTS 64-bit. They need:

* **The build tools:** a C++17 compiler, make and CMake (3.10 or later).
~~~~
$ sudo apt install build-essential cmake
~~~~
* **Google Test**, see [Setting up Google Test](#setting-up-google-test).
* **The X11 and Motif libraries**, for the tests of the Runtime Engine, the loaders, the ATK, the parts, the Rehearsal Player and the titles; FreeImage and freeglut for those of the ATK, the parts, the player and the titles; and the Python headers for those of the Digital Playprint and the titles.
~~~~
$ sudo apt install libx11-dev libxt-dev libxmu-dev libxi-dev libxpm-dev libmotif-dev \
    libfreeimage-dev freeglut3-dev python3-dev zlib1g-dev
~~~~
* **A display**, for the tests that open windows (the ATK stage, the parts, the Rehearsal Player and the titles). On a desktop they use $DISPLAY. Without one, install Xvfb; _Makefile.tests_ then runs those tests under `xvfb-run`.
~~~~
$ sudo apt install xvfb xauth
~~~~
* **Coin and SoXt** (the Open Inventor libraries of the Inventor stage and parts): the Magic Lantern forks, [magic-lantern-studio/coin](https://github.com/magic-lantern-studio/coin) and the `magiclantern` branch of [magic-lantern-studio/soxt](https://github.com/magic-lantern-studio/soxt) (see [Building Coin](Building-Coin)). If they are not installed in a system directory, add their install directories to the `CMAKE_PREFIX_PATH` environment variable (CMake reads it as well as `-DCMAKE_PREFIX_PATH`), and set `COIN_ROOT` and `SOXT_ROOT` to them: the tests of the Rehearsal Player and the titles add their "_lib_" directories to the library path of the programs that they run.
* **The Magic Lantern SDK installed in $MLE_ROOT**, in Release and Debug: the tests are built against the installed libraries, and the tests of the tools, the player and the titles run the installed programs. Build and install it with _$MLE_HOME/build/linux/Makefile.cmake_, and the titles with _Makefile.titles_ (see [SDK Build Environment for Linux Platform](SDK-Build-Environment-for-Linux-Platform)):
~~~~
$ cd $MLE_HOME/build/linux
$ make -f Makefile.cmake install
$ make -f Makefile.titles install
~~~~
* **The environment variables** `MLE_HOME` (the source tree), `MLE_ROOT` (the install directory, for example _/opt/MagicLantern_) and `MLE_WORKPRINTS` (_$MLE_ROOT/include_).

# Setting up Google Test

## Installing Google Test with apt

On Ubuntu, install the Google Test package. It has the headers, the built libraries (_libgtest.a_ and _libgtest_main.a_) and the CMake package files, so `find_package(GTest)` finds it without further set-up:

~~~~
$ sudo apt install libgtest-dev
~~~~

This is what the continuous integration of the Magic Lantern repositories uses.

## Building Google Test from Source

To use another version of Google Test than the one of the distribution, build it from source. Instructions for building and installing Google Test can be found in the README file (https://github.com/google/googletest/blob/master/googletest/README.md). The information in this wiki page supplements that document.

Make sure that 'git' is installed since the source will be retrieved from GitHub.

~~~~
$ sudo apt-get install git
~~~~

'cmake' is also required to build the source.

~~~~
$ sudo apt-get install cmake
~~~~

Retrieve the source.

~~~~
$ git clone https://github.com/google/googletest.git
~~~~

Build the Google Test library, ***libgtest.a***:

~~~~
$ cd googletest
$ mkdir build
$ cd build
$ cmake ..
$ make -j
$ sudo make install
~~~~
The library, _libgtest.a_, will be install in _/usr/local/lib_. The header files will be installed into _/usr/local/include/gtest_. Installed elsewhere, add its install directory to `CMAKE_PREFIX_PATH` (as an environment variable, or in the `-DCMAKE_PREFIX_PATH` of the CMake commands below).

> [!NOTE]
> If you see the following while running cmake
>
> CMake Error at CMakeLists.txt:4 (cmake_minimum_required):
>  CMake 3.13 or higher is required.  You are running version 3.10.2
>
> -- Configuring incomplete, errors occurred!
>
> Then use [this article](https://milicendev.netlify.app/article/install-the-latest-cmake-version-in-ubuntu-18-04-bionic/) to update your version of cmake.

# Building and Running All the Unit Tests

The Makefile [_$MLE_HOME/build/linux/Makefile.tests_](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) (mle-core-env) builds every unit test with CMake, in Release and Debug, in a "_\<name\>\_release_" and "_\<name\>\_debug_" directory next to its sources, and runs them with ctest:
~~~~
$ cd $MLE_HOME/build/linux
$ make -f Makefile.tests            # build all the unit tests
$ make -f Makefile.tests check      # build and run all the unit tests
$ make -f Makefile.tests clean      # clean the build directories
$ make -f Makefile.tests clobber    # remove the build directories
~~~~

Each suite has its own targets, named in the sections below: `<name>` builds it in Release and Debug, `<name>_check` runs it, and `_release` or `_debug` (`<name>_check_release`, for example) chooses one build type. `make -k` keeps going after a suite fails. The tests that open windows run under `xvfb-run` when it is installed, and on $DISPLAY otherwise.

`make -f Makefile.tests install` installs the Test Title in $MLE_ROOT (the titles tests build and install it themselves), and `uninstall` removes it.

# Executing libmlutil Tests

## Build and Run with CMake

The libmlutil unit tests are in "_util/linux/test_" of [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests libmlutil-test          # build, in Release and Debug
$ make -f Makefile.tests libmlutil-test_check    # build and run
~~~~

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S util/linux/test -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need _libmlutil_ in "_$MLE_ROOT/lib_".

## **Build the Core _util_ Unit Test Libraries [Deprecated]**

These instructions build the Core util unit test libraries for the Magic Lantern Studio tools, the Magic Lantern SDK for the OpenGL target, and the Magic Lantern Rehearsal Player. The Eclipse IDE development tool is used.

  * Eclipse Makefile: _"$MLE_HOME/Core/util/linux/test/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlutil-test* project.

In the Eclipse *ProjectExplorer*, right-click on the **libmlutil-test** project and select **"Build Project"** from the pop-up menu.

> [!NOTE]
> Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/Core/util/linux/test"*) and then run **"make distclean"**).

To install the library, right-click on the **libmlutil-test** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern SDK (OpenGL Target Platform) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlutiltest.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) 
_**libmlutiltest.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
  
where MLE_ROOT is currently _/opt/MagicLantern_.

## **Execute the Core _util_ Unit Test Libraries [Deprecated]**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

Todo: provide a screen shot of the Run Configuration here.

# Executing libmlmath Tests

## Build and Run with CMake

The libmlmath unit tests are in "_math/linux/libmlmathtest_" of [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests libmlmath-test          # build, in Release and Debug
$ make -f Makefile.tests libmlmath-test_check    # build and run
~~~~

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S math/linux/libmlmathtest -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need _libmlmath_ in "_$MLE_ROOT/lib_".

## **Build the Core _math_ Unit Test Libraries [Deprecated]**

These instructions build the Core math unit test libraries for the Magic Lantern Studio tools, the Magic Lantern SDK for the OpenGL target, and the Magic Lantern Rehearsal Player. The Eclipse IDE development tool is used.

  * Eclipse Makefile: _"$MLE_HOME/Core/math/linux/libmlmathtest/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlmathtest* project.

In the Eclipse *ProjectExplorer*, right-click on the **libmlmathtest** project and select **"Build Project"** from the pop-up menu.

> [!NOTE]
> Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/Core/math/linux/libmlmathtest"*) and then run **"make distclean"**).

To install the library, right-click on the **libmlmathtest** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern SDK (OpenGL Target Platform) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlmathtest.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) 
_**libmlmathtest.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
  
where MLE_ROOT is currently _/opt/MagicLantern_.

## **Execute the Core _math_ Unit Test Libraries [Deprecated]**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/libmlmath_Google_Test_Configuration.png|libmlmath Google Test]]
Figure 1: Run Configuration for libmlmath Google Test

# Executing libmlert Tests

## Build and Run with CMake

The Runtime Engine (libmlert) unit tests are in "_mlert/test/linux/libMLERT-test_" of [mle-core-mlert](https://github.com/magic-lantern-studio/mle-core-mlert). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests libmlert-test          # build, in Release and Debug
$ make -f Makefile.tests libmlert-test_check    # build and run
~~~~

The tests are built once for each flavor of the libraries (`runtime`, `rehearsal` and `inventor`), chosen with `MLERT_FLAVOR`; `libmlert-test_rehearsal_check`, for example, runs only the rehearsal flavor.

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S mlert/test/linux/libMLERT-test -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DMLERT_FLAVOR=rehearsal \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need _libmlert_ of the flavor in "_$MLE_ROOT/lib/\<flavor\>_", and _libDWP_, _libmlmath_ and _libmlutil_ in "_$MLE_ROOT/lib_" (and, for the runtime flavor, _libDPP_ and _libplayprint_).

## **Build the Core _mlert_ Unit Test Libraries [Deprecated]**

These instructions build the Core mlert unit test libraries for the Magic Lantern SDK. The Eclipse IDE development tool is used.

  * Eclipse Makefile: _"$MLE_HOME/Core/mlert/linux/runtime-unittest/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libmlert-runtime-test* project.

In the Eclipse *ProjectExplorer*, right-click on the **libmlert-runtime-test** project and select **"Build Project"** from the pop-up menu.

> [!NOTE]
> Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/Core/math/linux/libmlerttest"*) and then run **"make distclean"**).

To install the library, right-click on the **libmlert-runtime-test** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern SDK include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libmlerttest.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) 
_**libmlerttest.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
  
where MLE_ROOT is currently _/opt/MagicLantern_.

## **Execute the Core _mlert_ Unit Test Libraries [Deprecated]**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/libmlert_Google_Test_Configuration.png|libmlert Google Test]]
Figure 2: Run Configuration for libmlert Google Test

# Executing libDWP Tests

## Build and Run with CMake

The Digital Workprint (libDWP) unit tests are in "_DigitalWorkprint/test/linux/libDWP-test_" of [mle-core-dwp](https://github.com/magic-lantern-studio/mle-core-dwp). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests libDWP-test          # build, in Release and Debug
$ make -f Makefile.tests libDWP-test_check    # build and run
~~~~

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S DigitalWorkprint/test/linux/libDWP-test -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need _libDWP_, _libmlmath_ and _libmlutil_ in "_$MLE_ROOT/lib_". The tests of the DwpChecker tool are built when "_$MLE_ROOT/bin/DwpChecker_" is installed.

## **Build the Digital Workprint _libDWP_ Unit Test Libraries [Deprecated]**

These instructions build the Digital Workprint libDWP unit test libraries for the Magic Lantern SDK. The Eclipse IDE development tool is used.

  * Eclipse Makefile: _"$MLE_HOME/DigitalWorkprint/test/linux/libDWP-test/.project"_

Import the above Eclipse project by selecting **"File->Import..."**. This will bring up a *Import* dialog where you can choose **"Existing Projects into Workspace**" under the **"General"** tree item. Select **"Next>"** button to continue and browse to the above *libDWP-test* project.

In the Eclipse *ProjectExplorer*, right-click on the **libDWP-test** project and select **"Build Project"** from the pop-up menu.

> [!NOTE]
> Before building, you may need to first regenerate the autoconf environment. The easiest way to do this is from the command line. In a terminal, change to the project directory (i.e. *"cd $MLE_HOME/DigitalWorkprint/test/linux/libDWP-test"*) and then run **"make distclean"**).

To install the library, right-click on the **libDWP-test** project and select **"Make Targets->Build..."** from the pop-up menu. This will bring up a dialog panel showing the possible Make Targets for this project. Select **"install"** from *Target* list and then complete the action by selecting the **"Build"** button.

The library components that are built for the Magic Lantern SDK include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**libdwptest.a**_ | _"$MLE_ROOT/lib/"_ | Magic Lantern SDK (Debug) 
_**libdwptest.so**_ | _"$MLE_ROOT/lib"_ | Magic Lantern SDK (Debug) 
  
where MLE_ROOT is currently _/opt/MagicLantern_.

## **Execute the Digital Workprint _libDWP_ Unit Test Libraries [Deprecated]**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

# Executing libDPP Tests

## Build and Run with CMake

The Digital Playprint (libDPP) unit tests are in "_DigitalPlayprint/test/linux/libDPP-test_" of [mle-core-dpp](https://github.com/magic-lantern-studio/mle-core-dpp). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests libDPP-test          # build, in Release and Debug
$ make -f Makefile.tests libDPP-test_check    # build and run
~~~~

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S DigitalPlayprint/test/linux/libDPP-test -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need _libDPP_, _libplayprint_, _libDPPGen_, _libDWP_, _libmlmath_ and _libmlutil_ in "_$MLE_ROOT/lib_", and the mastering tools (_gengroup_, _genscene_, _genmedia_, _gentables_, _genppscript_, _gendpp_, _genmakefile_, _genant_ and the _dump_ tools) in "_$MLE_ROOT/bin_", which the tests run. Install all of them: the tests of the tools fail when one is missing. Only the tests that need a JDK or Ant (the Java id classes and the Java title) are skipped when those are not installed. See the [Unit Tests](https://github.com/magic-lantern-studio/mle-core-dpp/wiki/Unit-Tests) page of mle-core-dpp.

# Executing ATK Tests

## Build and Run with CMake

The Authoring Toolkit (ATK) unit tests are in "_ATK/test/linux/libAtk-test_" of [mle-atk](https://github.com/magic-lantern-studio/mle-atk). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests libmleatk-test          # build, in Release and Debug
$ make -f Makefile.tests libmleatk-test_check    # build and run
~~~~

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S ATK/test/linux/libAtk-test -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DATK_STAGE_TESTS=ON \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ xvfb-run -a -s "-screen 0 1280x1024x24" ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need _libmleatk_ and _libmlert_ in "_$MLE_ROOT/lib/rehearsal_", and _libDWP_, _libmlmath_ and _libmlutil_ in "_$MLE_ROOT/lib_". `ATK_STAGE_TESTS` (off by default, on in _Makefile.tests_) adds the tests that need the Inventor stage, Coin, SoXt and a display.

# Executing Loaders Tests

## Build and Run with CMake

The loaders (libmlloaders) unit tests are in "_Loaders/test/linux/libLoaders-test_" of [mle-loaders](https://github.com/magic-lantern-studio/mle-loaders). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests libmlloaders-test          # build, in Release and Debug
$ make -f Makefile.tests libmlloaders-test_check    # build and run
~~~~

The tests are built once for each flavor of the libraries (`runtime`, `rehearsal` and `inventor`), chosen with `LOADERS_FLAVOR`; `libmlloaders-test_rehearsal_check`, for example, runs only the rehearsal flavor.

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S Loaders/test/linux/libLoaders-test -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DLOADERS_FLAVOR=rehearsal \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need _libmlloaders_ and _libmlert_ of the flavor in "_$MLE_ROOT/lib/\<flavor\>_", and _libDWP_, _libmlmath_ and _libmlutil_ in "_$MLE_ROOT/lib_" (and, for the runtime flavor, _libDPP_ and _libplayprint_).

# Executing Parts Tests

## Build and Run with CMake

The parts (stages, sets, roles, actors and media references) unit tests are in "_Parts/test/linux/libParts-test_" of [mle-parts](https://github.com/magic-lantern-studio/mle-parts). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests parts-test          # build, in Release and Debug
$ make -f Makefile.tests parts-test_check    # build and run
~~~~

The tests are built once for each flavor of the libraries (`runtime`, `rehearsal` and `inventor`), chosen with `PARTS_FLAVOR`; `parts-test_rehearsal_check`, for example, runs only the rehearsal flavor.

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S Parts/test/linux/libParts-test -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DPARTS_FLAVOR=rehearsal \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ xvfb-run -a -s "-screen 0 1280x1024x24" ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They need the parts and _libmlert_ of the flavor in "_$MLE_ROOT/lib/\<flavor\>_", the Core libraries, and Coin, SoXt, FreeImage, Motif and Xt, and a display.

# Executing Rehearsal Player Tests

## Build and Run with CMake

The Rehearsal Player unit tests are in "_Players/test/linux/playerTest_" of [mle-players](https://github.com/magic-lantern-studio/mle-players). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests players-test          # build, in Release and Debug
$ make -f Makefile.tests players-test_check    # build and run
~~~~

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S Players/test/linux/playerTest -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ xvfb-run -a -s "-screen 0 1280x1024x24" ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They run the player "_$MLE_ROOT/bin/rehearsal/player_" (set another with `-DPLAYER_PROGRAM=`) on workprints of their own, with parts that they build, and need a display. A Debug player loads the Debug modules (with the postfix `d`) that a Debug build of the tests makes, so the Debug tests must run a Debug player: _Makefile.tests_ gives them the Debug player of _Makefile.cmake_'s build directory, "_$MLE_HOME/Players/rehearsal/build/player_debug/player_".

# Executing Titles Tests

## Build and Run with CMake

The titles unit tests are in "_Titles/test/linux/titleTest_" of [mle-titles](https://github.com/magic-lantern-studio/mle-titles). They are built with CMake against the libraries installed in $MLE_ROOT, and run with ctest.

With the [Makefile](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests), from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests titles-test          # build, in Release and Debug
$ make -f Makefile.tests titles-test_check    # build and run
~~~~

Or by hand, from the directory of the repository (`MLE_ROOT` set):
~~~~
$ cmake -S Titles/test/linux/titleTest -B build/test \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ xvfb-run -a -s "-screen 0 1280x1024x24" ctest --test-dir build/test --output-on-failure
~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) is linked with the Debug libraries (with the postfix `d`).

They run the installed titles: the Rehearsal Player, the Null title, the HelloWorld and HelloCube programs and modules (from _Makefile.titles_), the mastering tools, and the Test Title ("_Titles/test/linux/testTitle_"), which _Makefile.tests_ builds and installs before them. Run them one at a time (the default of ctest, not `-j`): the tests that compare pictures of the windows share the display.

# Google Test Resources

* [GitHub project](https://github.com/google/googletest)
* [Google Test User's Guide](https://google.github.io/googletest/)
* [Google Test Primer](https://github.com/google/googletest/blob/main/docs/primer.md)
* [Google Test Advanced Documentation](https://github.com/google/googletest/blob/main/docs/advanced.md)

# Using Google Test with Qt

To use Google Test with Qt Creator, you will need to set the **GOOGLETEST_DIR** environment variable to the directory where you installed the _googletest_ source (for example: _/media/workarea/msm/Projects/googletest_)