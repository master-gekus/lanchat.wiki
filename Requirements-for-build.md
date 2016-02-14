LanChat uses [MessagePack library](http://msgpack.org/) to pack messages, so this library should be installed on a system. I recommend use this library as a static (not shared) mode.

Because LanChat is Qt-based application, it requires for buils at least Qt-developement heades, libraries and executables. I recommend use QtCreator, but it possible to build LanChat with `qmake`.

### Linux
LanChat was tested with a g++ version 4.8.4. AFAIK, Where is no something special requirements. But building of `msgpack` will require `autotools` (see documentation of `msgpack`)

### Windows
LanChat was tested with a Visual Studio 2013 in 32-bit and 64-bit modes.

Sub-project [Gqx](https://github.com/master-gekus/Gqx), included into LanChat as submodule, use special names for `msgpack` libraries. By default, `msgpack` builder names it's own libraries as `msgpackc.lib` and puts it into different folders, depends on build type.

`Gqx` required special names for libraries, depends on build type:
* `msgpack.lib` - for x-86 release build
* `msgpackd.lib` - for x-86 debug build
* `msgpackx64.lib` - for x-64 release build
* `msgpackx64d.lib` - for x-64 debug build

You can rename (or create a copy with different name) libraries after building `msgpack`, or modify an solution file.