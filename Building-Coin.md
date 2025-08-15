The official source code for Coin 3D resides on Github (https://github.com/coin3d/coin). However, Wizzer Works has forked this source to https://github.com/magic-lantern-studio/coin in order to control the integrity of the software that works with Magic Lantern. Modifications to Coin source code are managed in a separate branch called _magiclantern_.

>[!Note]
> Magic Lantern is now using Coin v4.0.0 and support for version 3.1.3 has been deprecated.

## Table of Contents
* [Coin 3D for Linux](#coin-3d-for-linux)
  * [Building from Coin3D Github Project](#building-from-coin3d-github-project)
  * [Linux Coin 3D GUI Libraries](#linux-coin-3d-gui-libraries)
* [Coin 3D for Windows](#coin-3d-for-windows)
  * [Building from Coin3D Github Project](#building-from-coin3d-github-project-1)
  * [Windows Coin 3D GUI Libraries](#windows-coin-3d-gui-libraries)
* [Coin 3D Documentation](#coin-3d-documentation)

# Coin 3D for Linux
This section describes how to build Coin 3D for the Ubuntu 22.04 LTS 64-bit platform. Magic Lantern is currently using Coin 4.0.0.

## Building from Coin3D Github Project

The build instructions for the Linux Platform can be found at [Coin 4.0.0 Build Instructions For Linux](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Linux).

> This is the preferred method since the Github project source requires modifications (see [Coin 4.0.0 Modifications](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-4.0.0-Modifications))
> to work with the Magic Lantern components.

## Linux Coin 3D GUI Libraries

Coin 3D supports two Graphical User Interface libraries for Linux. These are

* SoXt - A GUI library for X11 Motif (legacy library)
* SoQt - A cross-platform GUI library (legacy library)

These libraries may be built by following the corresponding build instructions:

* [SoXt 1.4.0 Build Environment](https://github.com/magic-lantern-studio/soxt/wiki/SoXt-1.4.0-Build-Environment)

### Deprecated Instructions

* [[SoXt Build Instructions for Linux]]
* [[SoQt Build Instructions for Linux]]

-----

# Coin 3D for Windows
This section describes how to build Coin 3D for the Windows 10 platform. Magic Lantern is currently using Coin 4.0.0.

## Building from Coin3D Github Project
The build instructions for the Windows Platform can be found at [Coin 4.0.0 Build Instructions For Windows](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows).

> This is the preferred method since the Github project source requires modifications (see [Coin 4.0.0 Modifications](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-4.0.0-Modifications))
> to work with the Magic Lantern components.

## Windows Coin 3D GUI Libraries

Coin 3D supports two Graphical User Interface libraries for Windows. These are

* SoWin - A GUI library for Windows (legacy library)
* SoQt - A cross-platform GUI library (legacy library)

These libraries may be built by following the corresponding build instructions:

* [[SoWin Build Instructions for Windows]]
* [[SoQt Build Instructions for Windows]]

-----

# Coin 3D Documentation

Documentation for the Coin API may be found on Github at https://coin3d.github.io/Coin/html/.