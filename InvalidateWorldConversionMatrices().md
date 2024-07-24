Magic Lantern extension for [Coin](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-4.0.0-Modifications#coin-modifications).

~~~~~ C++

    /*!
      Invalidates world conversion matrices.
    */
    void
    SoDragger::invalidateWorldConversionMatrices() 
    {
      if (PRIVATE(this)->draggercache)
      {
    	SbMatrix m1 = PRIVATE(this)->draggercache->draggerToWorld;
        m1 = SbMatrix::identity();
    	SbMatrix m2 = PRIVATE(this)->draggercache->worldToDragger;
        m2 = SbMatrix::identity();
      }
    }
    
~~~~~