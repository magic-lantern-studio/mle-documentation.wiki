The Java Hex Editor may be used to inspect the Magic Lantern Digital Playprint and mastering artifacts (**.chk** files) that are used to build the playprint file. It may be used as a Magic Lantern Studio Eclipse plugin or as a standalone application.

# Table of Contents
* [Resources](#resources)
* [Build Source Code](#build-source-code)
  * [Retrieve the Source](#retrieve-the-source)
  * [Import and Build the Projects](#import-and-build-the-projects)

# Resources

* Sourceforge Web Site: https://sourceforge.net/projects/javahexeditor/
* wudsn-base Dependency: https://github.com/peterdell/wudsn-base
* javahexeditor User Guide: https://javahexeditor.sourceforge.io./

# Build Source Code

To build the plugin from source, use these instructions. The Java Hex Editor is dependent upon the **com.wudsn.tools.base** code.

## Retrieve the Source

````
git clone https://git.code.sf.net/p/javahexeditor/git javahexeditor
git clone git@github.com:peterdell/wudsn-base.git
````

## Import and Build the Projects

Import the following Eclipse projects:

* com.wudsn.tools.base
* com.wudsn.tools.base.standalone
* net.sourceforge.javahexeditor
* net.sourceforge.javahexeditor.standalone
* net.sourceforge.javahexeditor.plugin
* net.sourceforge.javahexeditor.feature
* net.sourceforge.javahexeditor.site (optional)

The code should automatically build upon import.