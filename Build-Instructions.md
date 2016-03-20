# This page is still under construction...

***
##  OSX based on MacPorts
(tested on 10.10.5 Yosemite)

### On console
```
cmake -DEIGEN3_INCLUDE_DIR=/opt/local/include/eigen3 -DOSG_DIR=/opt/local -DCMAKE_CXX_FLAGS=-std=c++11 ..
```

### Port definitions in official MacPorts tree
_There are still no ports for libbsdf and BSDFProcessor._



***
##  Windows based on MSYS2
(tested on 32 bit Vista and 64 bit W7)

### Prerequisites to install beforehand if one wants to use `Qt Creator`:
```
$ pacman -S base-devel
$ ARCH=mingw-w64-i686                # Set ARCH to "mingw-w64-x86_64" for 64 bit!
$ pacman -S $ARCH-gdb
$ pacman -S $ARCH-qt-creator
$ pacman -S $ARCH-eigen3
$ pacman -S $ARCH-OpenSceneGraph
```
(The latter actually installs with version 3.5.1 the developer branch of OSG, one should rather use version 3.4.0 as the stable version, which can be done by using a local package repository.)


### On the MinGW(32|64) console:
```
cmake -G"MSYS Makefiles" -DEIGEN3_INCLUDE_DIR=/mingw32/include/eigen3 -DCMAKE_CXX_FLAGS=-std=c++11 ..
```
or
```
cmake -G"MSYS Makefiles" -DEIGEN3_INCLUDE_DIR=/mingw64/include/eigen3 -DCMAKE_CXX_FLAGS=-std=c++11 ..
```


### Using Qt Creator
If one wants to use Qt Creator with Ninja, install this as well:
```
$ pacman -S $ARCH-ninja    # See above for setting the ARCH variable!
```

Pass this to Qt Creator's selected generator when calling cmake:
```
-DEIGEN3_INCLUDE_DIR=C:/msys32/mingw32/include/eigen3 -DCMAKE_CXX_FLAGS=-std=c++11
```
or
```
-DEIGEN3_INCLUDE_DIR=C:/msys64/mingw64/include/eigen3 -DCMAKE_CXX_FLAGS=-std=c++11
```

### Package definitions in [Alexey's MINGW-packages repo](https://github.com/Alexpux/MINGW-packages)
_There are offical PKGBUILDs for libbsdf and bsdfprocessor now._

Create a package description and build if for e.g. 32 bits only:
```
$ export MINGW_INSTALLS=mingw32
$ vim PKGBUILD
$ makepkg-mingw -sLf
```


***
## Windows using Microsoft Visual C++ Developer Studio
_Currently missing an easy way to install needed dependencies, as OSG's official binary builds are not available._
