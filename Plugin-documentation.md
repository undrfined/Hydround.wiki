## Compiling
Okay, first of all plugins **needs** to be compiled to shared library(.so, .dll). Also you need to compile plugin with hydround library.
```
g++ -shared -fPIC TestPlugin.cpp -o ../TestPlugin.so ../../hydround.so
```
Also, if you want use raknet, compile with libraknet.so. I recommend to use makefile:
```
all:
	@g++ -shared -fPIC TestPlugin.cpp -o ../TestPlugin.so ../../hydround.so
```
Then just type ```make``` to compile.