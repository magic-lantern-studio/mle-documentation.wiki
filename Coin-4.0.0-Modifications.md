This discussion outlines the modifications made to the Github Coin3D libraries. These modifications were made to version 4.0.0 of the Coin library. Some modifications were also made to version 1.5.0 of the SoWin library and version 1.4.0 of the SoXt library.

## Tale of Contents
* [Coin Modifications](#coin-modifications)
* [SoGui Modifications](#sogui-modifications)
* [SoXt Modifications](#soxt-modifications)
* [SoWin Modifications](#sowin-modifications)
* [SoQt Modifications](#soqt-modifications)

# **Coin Modifications**

The following modifications were made to the *coin** library:

  1. Added **[[SoTransformer2Dragger.cpp]]** to "_src/draggers_". 
  2. Added **[[SoTransformer2Dragger.h]]** to "_include/Inventor/draggers_". 
  3. Added **[[Transformer2Dragger.iv]]** to "_data/draggerDefaults_". 
  4. Added **[[Transformer2Dragger.h]]** to "_build/msvc8/data/draggerDefaults_". 
  5. Declared _invalidateWorldConversionMatrices()_ method in **SoDragger.h**. 
  6. Implemented _[[invalidateWorldConversionMatrices()]]_ method in **SoDragger.cpp**. 
  7. Added copy of **SoTransformer2Dragger.h** to **install-headers.bat** script. 
  8. Declared _setSwitchValue(SoNode *node, const int which)_ method to **SoTransformerDragger.h**. 
  9. Implemented _[[setSwitchValue]]_ method to **SoTransformerDragger.cpp**. 
  10. Added **[[SoTransformer2Manip.h]]** to "_include/Inventor/manips_". 
  11. Added **[[SoTransformer2Manip.cpp]]** to "_src/manips_". 
  12. Added copy of **SoTransformer2Manip.h** to **install-headers.bat** script. 
  13. Modified _SoDragger::initClasses()_ to add _SoTransformer2Dragger::initClass()_ entry. 
  14. Modified _SoInteraction::init()_ to add _SoTransformer2Manip::initClass()_ entry. 
  15. Modified _SoDragger::getPartToLocalMatrix()_ by adding the conditional "_if (PRIVATE(this)-&gt;draggercache) {...}_". 

These modifications are now available in the *magiclantern* branch in the **coin** Github project. Refer to https://github.com/magic-lantern-studio/coin for the source code.

# **SoGui Modifications**

The SoGui submodule is used by multiple Coin GUI toolkits.
* SoXt - Linux Xt GUI toolkit
* SoWin - Windows GUI toolkit
* SoQt - Qt GUI toolkit for Linux, Windows and Macintosh platforms
* SoWx - Linux WxWidgets GUI toolkit

The following modifications were made to the **sogui** submodule:

  1. Moved _setSeekMode(SbBool enable)_ method in **SoGuiViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries. 
  2. Moved _isSeekMode()_ method in **SoGuiViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  3. Moved _setSeekMode(SbBool enable)_ method in **SoGuiExaminerViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  4. Moved _setSeekMode(SbBool enable)_ method in **SoGuiFlyViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  5. Moved _setSeekMode(SbBool enable)_ method in **SoGuiPlaneViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.
  6. Moved _setSeekMode(SbBool enable)_ method in **SoGuiWalkViewer.h.in** from 'protected' to 'public'. This template is used by the SoXt, SoWin, SoQt and SoGtk libraries.

These modifications are now available in the *magiclantern* branch in the **sogui** Github project. Refer to https://github.com/magic-lantern-studio/sogui/tree/magiclantern for the source code.

# **SoXt Modifications**

The following modifications were made to the **soxt** library:

  1. Moved _setSeekMode(SbBool enable)_ method in **SoXtViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoXtViewer.h** is generated via **SoGuiViewer.h.in**. 
  2. Moved _isSeekMode()_ method in **SoXtViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoXtViewer.h** is generated via **SoGuiViewer.h.in**.
  3. Moved _setSeekMode(SbBool enable)_ method in **SoXtExaminerViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiExaminerViewer.h.in** in the _sogui_ submodule since **SoXtExaminerViewer.h** is generated via **SoGuiExaminerViewer.h.in**.
  4. Moved _setSeekMode(SbBool enable)_ method in **SoXtFlyViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiFlyViewer.h.in** in the _sogui_ submodule since **SoXtFlyViewer.h** is generated via **SoGuiFlyViewer.h.in**.
  5. Moved _setSeekMode(SbBool enable)_ method in **SoXtPlaneViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiPlaneViewer.h.in** in the _sogui_ submodule since **SoXtPlaneViewer.h** is generated via **SoGuiPlaneViewer.h.in**. 
  6. Moved _setSeekMode(SbBool enable)_ method in **SoXtWalkViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiWalkViewer.h.in** in the _sogui_ submodule since **SoXtWalkViewer.h** is generated via **SoGuiWalkViewer.h.in**. 

These modifications are now available in the *magiclantern* branch in the **soxt** Github project. Refer to https://github.com/magic-lantern-studio/soxt/tree/magiclantern for the source code.

# **SoWin Modifications**

  1. Moved _setSeekMode(SbBool enable)_ method in **SoWinViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoWinViewer.h** is generated via **SoGuiViewer.h.in**. 
  2. Moved _isSeekMode()_ method in **SoWinViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoWinViewer.h** is generated via **SoGuiViewer.h.in**. 
  3. Added "_static int haveIdleTasks(void)_" to **SoWin.h** by modifying the **SoGui.h.in** template. **SoWin.h** is generated from **SoGui.h.in**. 
  4. Added "_static void doIdleTasks(void_" to **SoWin.h** by modifying the **SoGui.h.in** template. **SoWin.h** is generated from **SoGui.h.in**. 
  5. Implemented **[[SoWin::haveIdleTasks()]]** method in **SoWin.cpp**. 
  6. Implemented **[[SoWin::doIdleTasks()]]** in **SoWin.cpp**. 

There modifications are now available in the *magiclantern* branch in the **sowin** Github project. Refer to https://github.com/magic-lantern-studio/sowin/tree/magiclantern for the source code.

# **SoQt Modifications**

The following modifications were made to the soxt library:

  1. Moved _setSeekMode(SbBool enable)_ method in **SoXtViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoXtViewer.h** is generated via **SoGuiViewer.h.in**.
  2. Moved _isSeekMode()_ method in **SoXtViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** in the _sogui_ submodule since **SoXtViewer.h** is generated via **SoGuiViewer.h.in**.
  3. Moved _setSeekMode(SbBool enable)_ method in **SoXtExaminerViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiExaminerViewer.h.in** in the _sogui_ submodule since **SoXtExaminerViewer.h** is generated via **SoGuiExaminerViewer.h.in**.
  4. Moved _setSeekMode(SbBool enable)_ method in **SoXtFlyViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiFlyViewer.h.in** in the _sogui_ submodule since **SoXtFlyViewer.h** is generated via **SoGuiFlyViewer.h.in**.
  5. Moved _setSeekMode(SbBool enable)_ method in **SoXtPlaneViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiPlaneViewer.h.in** in the _sogui_ submodule since **SoXtPlaneViewer.h** is generated via **SoGuiPlaneViewer.h.in**.
  6. Moved _setSeekMode(SbBool enable)_ method in **SoXtWalkViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiWalkViewer.h.in** in the _sogui_ submodule since **SoXtWalkViewer.h** is generated via **SoGuiWalkViewer.h.in**.

These modifications are now available in the *magiclantern* branch in the **soqt** Github project. Refer to https://github.com/magic-lantern-studio/soqt/tree/magiclantern for the source code.