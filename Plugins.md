# Plugins (Unreleased, WIP)

> :warning: **Like smake files, plugins are not sandboxed. Please be careful when installing plugins.**

## Installing a plugin
Find the Lua script(s) for your plugin and move them into your plugins directory.

## Executing a plugin
To execute a plugin simply type `smake -p <name>` replacing <name> with the name of the plugin. You can add any flags after that for the plugin to use.

## Creating a plugin
Creating a plugin is easy. Simply create a Lua file inside of your plugins directory and start writing code.

## Documentation

### Plugins.Register(name: string, callback: function)
Registers a new plugin with the specified name and callback.

### Plugins.ParseFlags(optstring: string)
Parses flags based on the optstring. This function uses `getopt` internally, look at the [specification](https://man7.org/linux/man-pages/man3/getopt.3.html) to see how to create `optstring`.

### Plugins.SerializeFlags()
Serializes all the flags passed to the plugin. For example, `smake -p test -a -b -c arg` would return `-a -b -c arg`.

### Plugins.Arguments
A table of arguments provided to the plugin. For example `smake -p test -a -b -c arg` would have `{ "-a", "-b", "-c", "arg" }` as its arguments.