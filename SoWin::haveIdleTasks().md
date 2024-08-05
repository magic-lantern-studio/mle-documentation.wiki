Magic Lantern extension for [SoWin](https://github.com/magic-lantern-studio/mle-documentation/wiki/Coin-4.0.0-Modifications#sowin-modifications).

~~~~~ C++

    // Added to support Magic Lantern MainLoop processing.
    int SoWin::haveIdleTasks(void)
    { return (SoWinP::idleSensorId != 0); }

~~~~~

Also added the following to **SoGui.h.in** for shared, common source in [sogui](https://github.com/magic-lantern-studio/sogui) submodule repository.

~~~~~ C++

#ifdef __COIN_SOWIN__
public:
  static int haveIdelTasks(void);
  static void doIdleTasks(void);
#endif // __COIN_SOWIN__

~~~~~