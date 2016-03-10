###  OSX based on MacPorts
(tested on 10.10.5 Yosemite)

```
cmake -DEIGEN3_INCLUDE_DIR=/opt/local/include/eigen3 -DOSG_DIR=/opt/local -DCMAKE_CXX_FLAGS=-std=c++11 ..
```


###  Windows based on MSYS2
(tested on 32 bit Vista and 64 bit W7)

```
cmake -DEIGEN3_INCLUDE_DIR=C:\[CORRECT PATH WITHIN MSYS2's DIRECTORY STRUCTURE] -DCMAKE_CXX_FLAGS=-std=c++11 ..
```

###  Windows using Microsoft Visual C++ Developer Studio
(currently missing an easy way to install needed dependencies, as OSG's official binary builds are not available)