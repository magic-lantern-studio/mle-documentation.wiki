~~~~~ C++

    /*!
      Invalidates world conversion matrices.
    */
    void
    SoDragger::invalidateWorldConversionMatrices() 
    {
      if (PRIVATE(this)-&gt;draggercache)
      {
    	SbMatrix m1 = PRIVATE(this)-&gt;draggercache-&gt;draggerToWorld;
        m1 = SbMatrix::identity();
    	SbMatrix m2 = PRIVATE(this)-&gt;draggercache-&gt;worldToDragger;
        m2 = SbMatrix::identity();
      }
    }
    
~~~~~