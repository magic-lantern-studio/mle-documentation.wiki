To get Qt 5.15.x working on your Apple Silicon Processor and, in addition, set up all required software to properly work together, use these QuickStart instructions.

> [!NOTE]
> All of this information was derived from the excellent website [How to set Qt 5.15 on Apple Silicon M1](https://tr0.medium.com/how-to-set-qt-5-15-on-apple-silicon-m1-336dbbb0b23e). Please reference this site for the original article.

## Install Xcode

For native development for macOS, you need to have XCode. Install it from the App Store.

Also, you have to configure the command line tools using _xcode-select_:

`````
sudo xcode-select --switch /Applications/Xcode.app
`````

## Install Homebrew

You can read about home-brew on the [official site](https://brew.sh/).

Homebrew installs [the stuff you need](https://formulae.brew.sh/formula/) that Apple (or your Linux system) doesn’t.
Homebrew installs packages to their directory and then symlinks their files into /opt/homebrew (on Apple Silicon, which is precisely our case).

We’ll install several applications via _brew_ later, so we must first install _brew_. Open **Terminal** and run this command:

`````
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
`````

The script explains what it will do and then pauses before it does it. Read about other [installation options](https://docs.brew.sh/Installation).