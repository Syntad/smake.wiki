# Globals

Smake has a few globals that configure the build environment regardless of what you are building.

> smake \
The smake global is used to add functions that can be called with Smake. If no name is provided to the Smake CLI it will attempt to call `smake.build`. This is an example of a function declared in the `smake` global. The `smake` global also includes `smake.config` which consists of the global and local configurations combined together.
> ```lua
> function smake.print(str)
>     print(str)
> end
> ```
> then run `smake print hello`.

> run \
The run function runs system command(s). There is no return value for `run` as it is intended to be used for basic commands. Look at [the smake build file](https://github.com/Syntad/smake/blob/main/smake.lua) for an example.

> runIn \
The runIn function runs system command(s) in a specified directory. The first argument is the directory and the arguments after are the commands to run.