This page discusses how to build the Magic Lantern SDK for MacOS platforms using the C++ implementation.

# Dependencies

The MacOS build of the Magic Lantern SDK has the following dependencies:

* Google **repo** command

## Install repo

Install Google Repo command using _**homebrew**_.

`````
brew install repo
`````

By default, **repo** will be installed in _/opt/homebrew/bin/repo_

# Assumptions

TBD

# Environment Variables

## MLE_HOME Environment Variable

Set the variable MLE_HOME to reference the home of the Magic Lantern source. This document assumes that it is set to "$HOME/Projects/MagicLanternStudio".

## MLE_ROOT Environment Variable

Set the variable MLE_ROOT to reference the root directory where the Magic Lantern components will be installed. This document assumes that it is set to "/opt/MagicLantern".

## MLE_WORKPRINTS Environment Variable

Set the variable MLE_WORKPRINTS to the root directory where Magic Lantern Digital Workprints can be located. This document assumes that it is set to $HOME/Projects/MagicLanternStudio.

The Magic Lantern Studio assumes that the Digital Workprints will be located under the $MLE_WORKPRINTS/workprints directory.

# Details

To build the Magic Lantern components using the Qt CtCreator C/C++ toolchain, use the following instructions.