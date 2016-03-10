###  Build instructions for OSX based on MacPorts
(tested on 10.10.5 Yosemite)

```
cmake -DEIGEN3_INCLUDE_DIR=/opt/local/include/eigen3 -DOSG_DIR=/opt/local -DCMAKE_CXX_FLAGS=-std=c++11 ..
```


###  Build instructions for Windows based on MSYS2
(tested on 32 bit Vista and 64 bit W7)

```
cmake -DEIGEN3_INCLUDE_DIR=C:\[CORRECT PATH WITHIN MSYS2's DIRECTORY STRUCTURE] -DCMAKE_CXX_FLAGS=-std=c++11 ..
```
