This page provides information on how to debug the Magic Lantern mtea title on the Linux platform.

# Table of Contents

* [Using Eclipse IDE](#using-eclipse-ide)
  * [Main Tab Configuration](#main-tab-configuration)
  * [Arguments Tab Configuration](#arguments-tab-configuration)
  * [Environment Tab Configuration](#environment-tab-configuration)
  * [Remaining Tab Configuration](#remaining-tab-configurations)
  * [Launch Debug Configuration](#launch-debug-configuration)

# Using Eclipse IDE

To debug the mtea title using the Eclipse IDE, you must first create a C/C++ Application _**Debug Configuration**_. Open up the "Debug Configurations" wizard using the "_Run->Debug Configurations..._" pull-down menu. Select the "New launch configuration" icon in the upper left-hand corner of the wizard.

Fill in the wizard information as follows:

## Main Tab Configuration

In the **Main** tab, select the **Project**, "_MlePlayers_", and **C/C++ Application**, "_src/player_". See Figure 1 below.

### Figure 1: Debug Configurations Main Tab
[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/DebuggingMteaTitle/Mtea-Debug-Configuration-Main.png]]

## Arguments Tab Configuration

In the **Arguments** tab, set the **Program arguments** to "_mtea.dwp_". Also specify the **Working directory** to "_/home/msm/Projects/Github-MagicLantern/mle-titles/Titles/mtea/src_". See Figure 2 below:

### Figure 2: Debug Configurations Arguments Tab
[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/DebuggingMteaTitle/Mtea-Debug-Configuration-Arguments.png]]

`Note that the /home/msm/Projects/Github-MagicLantern path will have to be adjusted to the location of your Working directory for the mtea title source.`

## Environment Tab Configuration

In the Environment tab, add two new environment variables:
* **LD_LIBRARY_PATH** - /opt/MagicLantern/lib:/opt/MagicLantern/lib/mle/rehearsal:/usr/local/lib
* **MLE_WORKPRINTS** - /home/msm/Projects/MagicLanternStudio

See Figure 3 below for the configuration:

### Figure 3: Debug Configurations Environment Tab
[[https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/DebuggingMteaTitle/Mtea-Debug-Configuration-Environment.png]]

### Remaining Tab Settings

You may leave the remaining tab configurations (**Debugger**, **Source** and **Common**) at their default settings.

### Launch Debug Configuration

Use the **Debug** button in the wizard to launch a debug session. This should bring up the Debug perspective where you can set breakpoints and begin debugging the title.