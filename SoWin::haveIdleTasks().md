

~~~~~ C++

    // Added to support Magic Lantern MainLoop processing.
    int SoWin::haveIdleTasks(void)
    { return (SoWinP::idleSensorId != 0); }

~~~~~