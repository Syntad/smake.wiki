# Building smake

In development smake is built by itself, but you can build it with basically any C++ compiler. If you're using g++, you can use the command below after modifying it for your environment.

## Building with smake

First make sure you are in the smake directory. If you already have smake installed from a prebuilt binary, all you have to do is download Lua as described below and run `smake`. If your system is Unix based, smake can most likely download Lua for you by running `smake install`. If Lua was added correctly, run `smake` and it will build everything for you.

> The default smake file will use `-static-libgcc -static-libstdc++` on Windows because it assumes it is using Mingw and creates a portable executable.

## Building with g++

* Get lua 5.4 source at https://www.lua.org/versions.html#5.4
* Build lua, for instructions on how to do so visit https://www.lua.org/manual/5.4/readme.html
* cd into the smake directory
* Run this build command, replacing LUA_PATH with the path to your lua build: `g++ *.cpp src/*.cpp -Iinclude -I LUA_PATH -L LUA_PATH -llua -std=c++2a`

For an example on how to build with g++, look at the `smake.lua` file that smake uses to build itself.