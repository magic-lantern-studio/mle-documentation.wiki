This page describes the Makefile targets for building the Magic Lantern components on Linux.

> :information_source: **Note**
> These targets have only been tested on the Ubuntu 18.04 LTS 64-bit platform

# Available Build Targets

The following build targets are available:

Target | Components | Location | Description
-- | -- | -- | --
libmlutil_stage |   |   | Generate Makefiles for libmlutil
libmlutil |   |   | Build all the util components for the 64-bit platform
libmlutil_clean |   |   | Clean all the util component artifacts
libmlutil_install |   |   | Install all the util components for the 64-bit platform
  | libmlutil.so | "$MLE_ROOT\lib" | Magic Lantern 64-bit Studio (Debug)
  | libmlutil.a | "$MLE_ROOT\lib" | Magic Lantern 64-bit Studio (Debug)
libmlutil_uninstall |   |   | Uninstall all the util components for the 64-bit platform

