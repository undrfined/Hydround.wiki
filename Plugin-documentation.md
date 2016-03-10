## First plugin
```Tip: You can view TestPlugin code to make your first plugin.```
Okay, first of all you need to create base class of your plugin. Next you need to register plugin and write one function:
```
#include <Hydround.h>

registerPlugin("Test plugin", "1.0", STARTUP, "__createPluginObject"); // NAME, VERSION, LOAD(POSTWORLD/STARTUP), function that return base class of plugin.

class TestPlugin {
// ...
};
extern "C" TestPlugin* __createPluginObject(){
return new TestPlugin;
}
```
You can copy-paste ```__createPluginObject``` function and replace ```TestPlugin``` with your base class name.
## Compiling
Okay, first of all plugins **needs** to be compiled to shared library(.so, .dll). Also you need to compile plugin with hydround library. Hydround will scan ```plugins``` directory to find plugins.
```
g++ -shared -fPIC TestPlugin.cpp -o ../TestPlugin.so ../../hydround.so
```
I recommend to use makefile:
```
all:
	@g++ -shared -fPIC TestPlugin.cpp -o ../TestPlugin.so ../../hydround.so
```
Then just type ```make``` to compile.