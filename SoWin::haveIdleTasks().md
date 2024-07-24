Magic Lantern extension for [SoWin](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-4.0.0-Modifications#sowin-modifications).

~~~~~ C++

    // Added to support Magic Lantern MainLoop processing.
    int SoWin::haveIdleTasks(void)
    { return (SoWinP::idleSensorId != 0); }

~~~~~