This page discusses how to set up Google Test for Magic Lantern code targeting the MacOS platform.

# Table of Contents
* [Setting up Google Test](#setting-up-google-test)
* [Executing libmlutil Tests](#executing-libmlutil-tests)
* [Executing libmlmath Tests](#executing-libmlmath-tests)
* [Executing libmlert Runtime Tests](#executing-libmlert-runtime-tests)
* [Executing libDWP Tests](#executing-libDWP-tests)
* [Google Test Resources](#google-test-resources)
* [Using Google Test with Qt](#using-google-test-with-qt)

# Setting up Google Test

_**gtest**_ may be installed on the MacOS by using **Homebrew**. From the terminal window on the Mac, use

~~~~
brew install googletest
~~~~

The library, _libgtest.a_, will be install in _/opt/homebrew/Cellar/googletest/1.14.0/lib_. The header files will be installed into _/opt/homebrew/Cellar/googletest/1.14.0/include/gtest_.

> [!NOTE]
> The above directory location may vary from _1.14.0_, depending on which version of googletest will be installed by Homebrew.

# Executing libmlutil Tests

## **Build the Core _util_ Unit Test Libraries**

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

## **Execute the Core _util_ Unit Test Libraries**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

Todo: provide a screen shot of the Run Configuration here.

# Executing libmlmath Tests

## **Build the Core _math_ Unit Test Libraries**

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

## **Execute the Core _math_ Unit Test Libraries**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/libmlmath_Google_Test_Configuration.png|libmlmath Google Test]]
Figure 1: Run Configuration for libmlmath Google Test

# Executing libmlert Runtime Tests

## **Build the Core _mlert_ Unit Test Libraries**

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

## **Execute the Core _mlert_ Unit Test Libraries**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/libmlert_Google_Test_Configuration.png|libmlert Google Test]]
Figure 2: Run Configuration for libmlert Google Test

# Executing libDWP Tests

## **Build the Digital Workprint _libDWP_ Unit Test Libraries**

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

## **Execute the Digital Workprint _libDWP_ Unit Test Libraries**

To execute the unit tests, create a "Run Configuration" where the "C/C++ Application" is set to **"exampleProgram/.libs/exampleProgram"**. Output is generated in the **"Console"** window.

# Google Test Resources

* [GitHub project](https://github.com/google/googletest)
* [Google Test User's Guide](https://google.github.io/googletest/)
* [Google Test Primer](https://github.com/google/googletest/blob/main/docs/primer.md)
* [Google Test Advanced Documentation](https://github.com/google/googletest/blob/main/docs/advanced.md)

# Using Google Test with Qt

To use Google Test with Qt Creator, you will need to set the **GOOGLETEST_DIR** environment variable to the directory where you installed the _googletest_ source (for example: _/media/workarea/msm/Projects/googletest_)