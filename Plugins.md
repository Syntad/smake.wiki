# Plugins (Unreleased, WIP)

> :warning: **Like smake files, plugins are not sandboxed. Please be careful when installing plugins.**

> :white_check_mark: **Plugins have access to the smake api, so you can use any libraries or globals you would use in a smake file.**

## Installing a plugin
Find the Lua script(s) for your plugin and move them into your plugins directory.

## Executing a plugin
To execute a plugin simply type `smake -p <name>` replacing <name> with the name of the plugin. You can add any flags after that for the plugin to use.

## Creating a plugin
Creating a plugin is easy. Simply create a Lua file with the name of your plugin inside of your plugins directory and start writing code.

## Documentation

### Plugin.ParseFlags(optstring: string)
Parses flags based on the optstring. This function uses `getopt` internally, look at the [specification](https://man7.org/linux/man-pages/man3/getopt.3.html) to see how to create `optstring`.

### Plugin.SerializeFlags()
Serializes all the flags passed to the plugin. For example, `smake -p test -a -b -c arg` would return `-a -b -c arg`.

### Plugin.Arguments
A table of arguments provided to the plugin. For example `smake -p test -a -b -c arg` would have `{ "-a", "-b", "-c", "arg" }` as its arguments.

## Example
Here is a super simple echo plugin. The code is stored inside of `echo.lua` in the plugins directory.

```lua
print(Plugin.SerializeFlags())
```

Now echo "Hello World!" by typing `smake -p echo Hello World!`