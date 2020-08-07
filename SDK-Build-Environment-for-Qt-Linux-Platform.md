This page discusses how to build the Magic Lantern SDK for Linux platforms using the Qt and Open Inventor technologies.

# Table of Contents
* [Dependencies](#dependencies)

# Dependencies

The Magic Lantern SDK for Qt depends on many of the core components utilized by the Linux Platform. Instructions for building these components may be found on the [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform) wiki page. However, all of the components built on that page are not necessary for the Qt Platform (since we will be building the parts targeting Qt instead).

When setting up the build environment, follow the instructions for Coin v4.0.0. We will also be using the SoQt v1.6.0 library (instead of SoXt).

Build the following core components:
  * [Build the Core util Library for Tools](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-core-util-library-for-tools)
  * [Build the Core math Libraries](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-core-math-libraries)
  * [Build the Digital Workprint Libraries](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-digital-workprint-libraries)
  * [Build the Digital Playprint Libraries](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-digital-playprint-libraries)
  * [Build the Digital Playprint Runtime Library for Tools](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-digital-playprint-runtime-library-for-tools)
  * [Build the Mastering Library and Tools](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-mastering-library-and-tools)
  * [Build the Magic Lantern Runtime Engine Libraries](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-magic-lantern-runtime-engine-libraries)