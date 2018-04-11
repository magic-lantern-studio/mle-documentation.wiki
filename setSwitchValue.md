~~~~~ C++

    void
    SoTransformerDragger::setSwitchValue(SoNode *node, const int which)
    {
      SoSwitch *sw = (SoSwitch *)node;
      SoInteractionKit::setSwitchValue(sw, which);
    }
    
~~~~~