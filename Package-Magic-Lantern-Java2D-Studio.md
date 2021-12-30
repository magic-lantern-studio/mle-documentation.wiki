This page describes how to create a Eclipse product for Magic Lantern Java2D Studio

# Table of Contents
* [Overview](#overview)
* [Eclipse product dialog](#eclipse-product-dialog)

# Overview

A distributable package for the Magic Lantern Java2D Studio IDE may be created by using the ***java2dstudio.product*** definition found in the **com.wizzer.mle.studio.java2d.branding** plugin.

Select the **Eclipse Product export wizard** link found in the ***Exporting*** section of the *java2dstudio.product* tool. Use the wizard to package and export the product defined by this configuration.

:information_source: **Note**: For Linux packaging, use the _**java2dstudio-linux.product**_ definition.

# Eclipse product dialog

The following figure shows the dialog used to generate a Magic Lantern Java2d Studio Eclipse product.

TBD - insert image here.
Figure 1: Eclipse product dialog

The product will be created in the root directory, **MagicLantern**, in the destination directory, _/home/msm/Projects/Github-MagicLantern/mle-core-env/build/InstallBuilder/Java2D/stage_.

ℹ️ **Note**: Change the destination directory to one that is local on your development platform.

The destination directory will contain three main artifacts when the build is complete:

| Artifact | Description |
|----------|-------------|
| logs.zip | A zip file containing logs that were generated while creating the product. |
| MagicLantern | The root directory for the product. |
| repository | The directory containing the generated (p2) update site. |