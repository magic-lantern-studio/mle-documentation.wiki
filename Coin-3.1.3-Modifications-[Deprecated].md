>[!Note]
> Support for Coin 3.1.3 has been deprecated. Please use Coin 4.x with these modifications
> [Coin 4.0.0 Modifications](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Modifications).

This discussion outlines the modifications made to Kongsberg SIM's Coin library. These modifications were made to version 3.1.3 of the Coin3D library. Some modifications were also made to version 1.5.0 of the SoWin library. 

### **Coin3D Modifications**

  1. Added **[[SoTransformer2Dragger.cpp]]** to "_src/draggers_". 
  2. Added **[[SoTransformer2Dragger.h]]** to "_include/Inventor/draggers_". 
  3. Added **[[Transformer2Dragger.iv]]** to "_data/draggerDefaults_". 
  4. Added **[[Transformer2Dragger.h]]** to "_build/msvc8/data/draggerDefaults_". 
  5. Declared _invalidateWorldConversionMatrices()_ method in **SoDragger.h**. 
  6. Implemented _[[InvalidateWorldConversionMatrices()]]_ method in **SoDragger.cpp**. 
  7. Added copy of **SoTransformer2Dragger.h** to **install-headers.bat** script. 
  8. Declared _setSwitchValue(SoNode *node, const int which)_ method to **SoTransformerDragger.h**. 
  9. Implemented _[[setSwitchValue]]_ method to **SoTransformerDragger.cpp**. 
  10. Added **[[SoTransformer2Manip.h]]** to "_include/Inventor/manips_". 
  11. Added **[[SoTransformer2Manip.cpp]]** to "_src/manips_". 
  12. Added copy of **SoTransformer2Manip.h** to **install-headers.bat** script. 
  13. Modified _SoDragger::initClasses()_ to add _SoTransformer2Dragger::initClass()_ entry. 
  14. Modified _SoInteraction::init()_ to add _SoTransformer2Manip::initClass()_ entry. 
  15. Modified _SoDragger::getPartToLocalMatrix()_ by adding the conditional "_if (PRIVATE(this)-&gt;draggercache) {...}_". 

These modifcations are now available in the *magiclantern* branch in the new Coin3D Sourceforge project. Refer to https://sourceforge.net/p/coin3d/code/ci/magiclantern/tree/ for the source code.

### **SoWin Modifications**

  1. Moved _setSeekMode(SbBool enable)_ method in **SoWinViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** since **SoWinViewer.h** is generated via **SoGuiViewer.h.in**. 
  2. Moved _isSeekMode()_ method in **SoWinViewer.h** from 'protected' to 'public'. This was done by modifying the template **SoGuiViewer.h.in** since **SoWinViewer.h** is generated via **SoGuiViewer.h.in**. 
  3. Added "_static int haveIdleTasks(void)_" to **SoWin.h** by modifying the **SoGui.h.in** template. **SoWin.h** is generated from **SoGui.h.in**. 
  4. Added "_static void doIdleTasks(void_" to **SoWin.h** by modifying the **SoGui.h.in** template. **SoWin.h** is generated from **SoGui.h.in**. 
  5. Implemented **[[SoWin::haveIdleTasks()]]** method in **SoWin.cpp**. 
  6. Implemented **[[SoWin::doIdleTasks()]]** in **SoWin.cpp**. 

There modifications are now available in the *magiclantern* branch in the new Coin3D-SoWin Sourceforge project. Refer to https://sourceforge.net/p/coin3d-sowin/code/ci/magiclantern/tree/ for the source code.
