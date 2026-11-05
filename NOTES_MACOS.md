## STATUS

Eigen 3.0 beta



## PYTHON 3.14 MIGRATION STATUS
see dev docs for details inlcuding archive

## requirements 

MIN macOS 11.0 (libc++ min now)

system python at /Library/Frameworks/Python.framework/Versions/3.14/bin/python3

this is expected to be installed from Python.org





## Known issues 
(will fix)


## Limitations (will not change)
- can only load plugins of same architecture , i.e. intel 64 bit only , or arm only, no bridging
- no universal binary
- 64 bit only is being released/supported


## currently not support
- EigenCommander & EigenBrowser


## BUILDING on macos


SCons is the build system used, but there both CMake and Makefile wrappers 

### makefile example - arm  build
export BUILD_TARGET=arm
make
make mpkg

### makefile example - 64 bit intel  build
export BUILD_TARGET=x86_64
make
make mpkg

------


## Code issues/notes

