OpenLoco is currently only available in 32-bit. As a result, building OpenLoco is a little trickier on Ubuntu. This guide assumes that you are using Ubuntu on the x86-64 (64-bit Intel/AMD) architecture. Following the guide should get you a working version of the game.

**Warning:** Following these instructions on Ubuntu 24.04 may remove needed system packages, preventing the computer from booting. Proceed at your own risk.

## Installing prerequisites
First, we'll add support for the i386 architecture (32-bit Intel):
```sh
$ sudo dpkg --add-architecture i386
```
Next, we make sure the package manager is up to date:
```sh
$ sudo apt-get update
$ sudo apt-get upgrade
```
Then, install the toolchain and dependencies as follows:
```sh
$ sudo apt-get install --no-install-recommends -y \
    pkg-config:i386 \
    g++-multilib \
    cmake \
    git \
    ninja-build \
    libopenal-dev:i386 \
    libsdl2-dev:i386 \
    libpng-dev:i386 \
    libgtest-dev:i386
```

## Setting up the OpenLoco repository
In the desired directory, run:
```sh
$ git clone --recursive https://github.com/OpenLoco/OpenLoco.git
$ mkdir -p build OpenLoco/build
$ cd OpenLoco/build
```

## Compiling OpenLoco

To compile, we first need to invoke CMake. Normally, this is trivial, but on 64-bits Ubuntu, this currently involves telling it where the libraries reside. The following is correct for Ubuntu 18.04:
```sh
$ CXXFLAGS="-m32" cmake -G Ninja \
    -DCMAKE_BUILD_TYPE=release \
    -DOPENLOCO_USE_CCACHE=OFF \
    -DSDL2_DIR=/usr/lib/i386-linux-gnu/cmake/SDL2 \
    -DPNG_LIBRARY=/usr/lib/i386-linux-gnu/libpng16.so \
    -DPNG_PNG_INCLUDE_DIR=/usr/include \
    -DZLIB_LIBRARY=/usr/lib/i386-linux-gnu/libz.so \
    ..
```
Next, we can invoke Ninja to build!
```sh
$ ninja -j$(getconf _NPROCESSORS_ONLN)
```
Here, `-j$(getconf _NPROCESSORS_ONLN)` means we use the number of CPU threads to build object files asynchronously.

## Running the game
Assuming the compilation process went successfully, all we need to do now is link the OpenLoco `data` directory:
```sh
$ ln -s ../data
```
Now, just run the game:
```sh
$ ./OpenLoco
```
You will be prompted to select the directory containing the original game files. Have fun!
