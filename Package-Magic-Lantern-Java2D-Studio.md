This page describes how to create a Eclipse product for Magic Lantern Java2D Studio

# Table of Contents
* [Overview](#overview)
  * [Resources](#resources)
* [Export Eclipse Product](#export-eclipse-product)
  * [Run mlestudio](#run-mlestudio)

# Overview

A distributable package for the Magic Lantern Java2D Studio IDE may be created by using the ***java2dstudio.product*** definition found in the **com.wizzer.mle.studio.java2d.branding** plugin.

Bring up the product wizard by double-clicking on the file in the _**Package Explorer**_. Select the **Eclipse Product export wizard** link found in the ***Exporting*** section of the *java2dstudio.product* wizard. Use the wizard to package and export the product defined by this configuration.

:information_source: **Note**: For Linux packaging, use the _**java2dstudio-linux.product**_ definition.

## Resources

A good tutorial on how to create an Eclipse product can be found at [Eclipse product and application deployment - Tutorial](https://www.vogella.com/tutorials/EclipseProductDeployment/article.html). This tutorial also identifies the information contained in the product wizard tabs.

# Export Eclipse Product

The following figure shows the dialog used to generate a Magic Lantern Java2d Studio Eclipse product.

![Eclipse Product Wizard for Magic Lantern Java2D Studio](https://github.com/magic-lantern-studio/mle-documentation/blob/master/images/EclipseProductWizardForMagicLanternJava2DStudio.png)

_Figure 1: Eclipse product dialog_

The product will be created in the root directory, **MagicLantern**, in the destination directory, _/home/msm/Projects/MagicLanternStudio/build/InstallBuilder/Java2D/stage_.

:information_source: **Note**: Change the destination directory to one that is local on your development platform.

The destination directory will contain three main artifacts when the build is complete:

| Artifact | Description |
|----------|-------------|
| logs.zip | A zip file containing logs that were generated while creating the product. |
| MagicLantern | The root directory for the product. |
| repository | The directory containing the generated (p2) update site. |

The generated executable for the product will be found in the _MagicLantern_ directory. It is named _**mlestudio**_.

## Run mlestudio

To execute the Magic Lantern Java2D Studio IDE, start the studio from the command line.

````
cd /home/msm/Projects/MagicLanternStudio/build/InstallBuilder/Java2D/stage/MagicLantern
./mlestudio
````

Make sure that **$MLE_ROOT/bin** (i.e. /opt/MagicLantern/bin) is in your _PATH_ so that the mastering tools can be found.

:information_source: **Note**: Selecting _mlestudio_ from the File Browser may not work since _$MLE_ROOT/bin_ may not be in the PATH variable when launching the product this way.