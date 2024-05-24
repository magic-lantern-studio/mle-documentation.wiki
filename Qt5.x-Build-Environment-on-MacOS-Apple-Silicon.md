To get Qt 5.15.x working on your Apple Silicon Processor and, in addition, set up all required software to properly work together, use these QuickStart instructions.

> ![NOTE]
> All of this information was derived from the excellent website [How to set Qt 5.15 on Apple Silicon M1](https://tr0.medium.com/how-to-set-qt-5-15-on-apple-silicon-m1-336dbbb0b23e). Please reference this site for the original article.

## Xcode

For native development for macOS, you need to have XCode. Install it from the App Store.

Also, you have to configure the command line tools using _xcode-select_:

`````
sudo xcode-select --switch /Applications/Xcode.app
`````
