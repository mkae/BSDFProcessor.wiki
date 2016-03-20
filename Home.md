# Build Instructions

[Instructions for OSX and Windows](Build Instructions)


# Install Instructions for pre-built binaries:

MSYS2 (to be installed from its [download page](http://msys2.github.io/)) followed by this on a MSYS console:
```
$ ARCH=mingw-w64-i686                # Set ARCH to "mingw-w64-x86_64" for 64 bit!
$ pacman -S $ARCH-bsdfprocessor
```
The binary packages are actually downloaded from [here](http://repo.msys2.org/mingw/).

_(Note: The official installation of `bsdfprocessor` is actually using `OpenSceneGraph`'s developer version 3.5.1, which isn't recommended by BSDFProcessor's developer. Instead one should use the last stable version 3.4.0, which is currently not set up anymore.)_