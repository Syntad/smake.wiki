# Globals

Smake has a few globals that configure the build environment regardless of what you are building.

> smake \
The smake global is used to add functions that can be called by build flags. `smake.init` is called any time the Smake file is ran. `smake.build` is called by default unless other function flags are present and `b` is absent. Check [flags](flags) for more information. \
Adding a function to `smake` will allow you to call it with the Smake CLI. For example, you could do something like
> ```lua
> function smake.print(str)
>     print(str)
> end
> ```
> then run `smake print hello`.

> using \
The using function specifies what smake libraries you are using. For example, if you are building with g++ you would call `using('g++')`. See [libraries](libraries) for more information.

> run \
The run function runs system command(s). There is no return value for `run` as it is intended to be used for basic commands. Look at [the smake build file](https://github.com/Syntad/smake/blob/main/make.lua) for an example.

> runIn \
The runIn function runs system command(s) in a specified directory. The first argument is the directory and the arguments after are the commands to run.