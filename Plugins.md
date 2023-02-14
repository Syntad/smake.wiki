# Plugins

> :warning: **Like smake files, plugins are not sandboxed. Please be careful when installing plugins.**

> :white_check_mark: **Plugins have access to the smake api, so you can use any libraries or globals you would use in a smake file.**

## Installing a plugin
Find the Lua script(s) for your plugin and move them into your plugins directory.

## Executing a plugin
To execute a plugin simply type `smake -p <name>` replacing <name> with the name of the plugin. You can add any flags after that for the plugin to use.

## Creating a plugin
Creating a plugin is easy. Simply create a Lua file with the name of your plugin inside of your plugins directory and start writing code.

## CLI Documentation

> :warning: **It is recommended to always use `Plugin.Command` for CLI plugins so things don't error when imported in a Smake file. Fields available in the Plugin API for CLI execution will not exist when being imported.**

Start by making a `Plugin.Command` function that is invoked through the Smake CLI. Look below for examples.

### Plugin.ParseFlags(optstring: string)
Parses flags based on the optstring. This function uses `getopt` internally, look at the [specification](https://man7.org/linux/man-pages/man3/getopt.3.html) to see how to create `optstring`.

### Plugin.SerializeFlags()
Serializes all the flags passed to the plugin. For example, `smake -p test -a -b -c arg` would return `-a -b -c arg`.

### Plugin.Arguments
A table of arguments provided to the plugin. For example `smake -p test -a -b -c arg` would have `{ "-a", "-b", "-c", "arg" }` as its arguments.

## Import Documentation

> :warning: **Keep globals to a minimum to prevent polluting the main Smake environment. The global environment is shared between all plugins and the main Smake file.**

To allow your plugin to be imported in a Smake file, simply make a `Plugin.Import` function and return anything necessary. To import a plugin, simply call `import` with the plugin's name. If you give `import` true as a second argument, all tables returned from the plugin will be made global.

## Example
Here is a super simple echo plugin. The code is stored inside of `echo.lua` in the plugins directory.

```lua
function Plugin.Command()
    print(Plugin.SerializeFlags())
end

function Plugin.Import()
    return print
end
```

This plugin can be invoked through the CLI \
`smake -p echo Hello World!` \
or imported in a Smake file
```lua
local echo = import('echo')
echo('Hello World!')
```