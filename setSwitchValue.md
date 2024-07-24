Magic Lantern extension for [Coin](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-4.0.0-Modifications#coin-modifications).

~~~~~ C++

    void
    SoTransformerDragger::setSwitchValue(SoNode *node, const int which)
    {
      SoSwitch *sw = (SoSwitch *)node;
      SoInteractionKit::setSwitchValue(sw, which);
    }
    
~~~~~