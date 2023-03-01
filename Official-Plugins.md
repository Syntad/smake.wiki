# Official Plugins

## Notes
> Arguments in descriptions are formatted as \<name>

## gpp
All functions can be called more than once, but some will override the value if called multiple times. This plugin can also be called through the CLI by giving it an input file that calls all the build functions. For example, the plugin could be invoked with `smake -p smake/gpp main.lua`. To see an example of how to use this plugin in a Smake file, look at the [Smake build file](https://github.com/Syntad/smake/blob/main/smake.lua).

### standard(std: string)
Specifies the c++ standard. This is equivalent to the `-std=<std>`.

### input(...: string)
Specifies the input path(s). This is equivalent to `<name1> <name2> ...`.

### include(includePath: string, libPath: string?, libName: string?)
Adds an include folder, possibly a library path, and possibly a library name. This is equivalent to `-I<includePath> -L<libPath> -l<libName>`.

### include(includePaths: array<string>)
Adds all include paths in the array. This is equivalent to `-I<includePaths[0]> -I<includePaths[1]> ...`.

### output(name: string)
Specifies the output path. This is equivalent to `-o<name>`

### flags(flags: string)
Adds flags to the g++ command. This is equivalent to `<flags>`.

### build()
Finalizes the build and runs the build command.

### generateCompileFlags()
Generates `compile_flags.txt` for clangd.