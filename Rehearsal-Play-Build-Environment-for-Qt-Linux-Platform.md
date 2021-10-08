The Magic Lantern Rehearsal Player allows one to test Magic Lantern titles without mastering to a target platform. The Rehearsal Player uses the Digital Workprint to specify corresponding parts (Actors/Roles/Sets) that utilize Open Inventor technology.

This page describes how to build the Rehearsal Player for the Qt Linux Platform

# Table of Contents
* [Dependencies](#dependencies)
* [Details](#details)
  * [Build the Magic Lantern Rehearsal Player](#build-the-magic-lantern-rehearsal-player)

# Dependencies

Before building the Magic Lantern Rehearsal Player for Linux, the Magic Lantern SDK for the Linux Platform must be constructed. Instructions for doing this may be found on the [SDK Build Environment for Qt Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Qt-Linux-Platform) wiki page.

# Details

After building the Magic Lantern SDK, use the following instructions to build and execute the Rehearsal Player.

## Build the Magic Lantern Rehearsal Player
These instructions build the Magic Lantern Rehearsal Player.

* Qt Project: "$MLE_HOME/Players/rehearsal/build/qt/mleplayer/.mleplayer.pro"

Import the above Eclipse project by selecting "File->Import...". This will bring up a Import dialog where you can choose "Existing Projects into Workspace" under the "General" tree item. Select "Next>" button to continue and browse to the above linux project.

In the Eclipse ProjectExplorer, right-click on the MlePlayers project and select "Build Project" from the pop-up menu.

The executable components that are built include

Library	Directory Location	Component
player	"$MLE_ROOT/bin"	Magic Lantern Rehearsal Player (Debug)

> **_Note:_** Make sure that $MLEROOT/bin is in your environment PATH.