# This page is still under construction...

###  OSX based on MacPorts
(tested on 10.10.5 Yosemite)

```
cmake -DEIGEN3_INCLUDE_DIR=/opt/local/include/eigen3 -DOSG_DIR=/opt/local -DCMAKE_CXX_FLAGS=-std=c++11 ..
```

_There are still no ports for libbsdf and BSDFProcessor._



###  Windows based on MSYS2
(tested on 32 bit Vista and 64 bit W7)

Prerequisites to install beforehand:
```
$ pacman -S base-devel
$ pacman -S gdb
$ pacman -S eigen3
$ pacman -S OpenSceneGraph
```
(The latter actually installs with version 3.5.1 the developer branch of OSG, one should rather use version 3.4.1 as the stable version.)


If one wants to use Qt Creator, install this as well:
```
$ pacman -S ninja
```


On the console:
```
cmake -G"MinGW Makefiles" -DEIGEN3_INCLUDE_DIR=C:\[CORRECT PATH WITHIN MSYS2's DIRECTORY STRUCTURE] -DCMAKE_CXX_FLAGS=-std=c++11 ..
```

Pass this in Qt Creator to the "Ninja" generator when calling cmake:
```
-DEIGEN3_INCLUDE_DIR=C:\[CORRECT PATH WITHIN MSYS2's DIRECTORY STRUCTURE] -DCMAKE_CXX_FLAGS=-std=c++11 ..
```

_There are still no PKGBUILDs for libbsdf and BSDFProcessor._


###  Windows using Microsoft Visual C++ Developer Studio
(currently missing an easy way to install needed dependencies, as OSG's official binary builds are not available)
