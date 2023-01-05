Enable Antistasi Plus as ordinary mod, then fill mission config with this:

```cpp
class Missions {
   class Mission1 {
       template ="Antistasi_mapname.mapname";
       difficulty = "Custom";
       class Params {
          autoLoadLastGame = 60;
          LogLevel = 2;
          A3A_logDebugConsole = 1;
     };
  };
};
```
