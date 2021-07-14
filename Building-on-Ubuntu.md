OpenLoco is currently only available in 32-bits. As a result, building OpenLoco is a little trickier on Ubuntu. This guide assumes that you are using Ubuntu on the x86-64 (64-bits Intel/AMD) architecture. Following the guide should get you a working version of the game.

## Installing prerequisites

First, we'll add support for the i386 architecture (32-bits Intel):
```
$ sudo dpkg --add-architecture i386
```

Next, we bring make sure the package manager is up to date:
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

Then, install the toolchain and dependencies as follows:
```
$ sudo apt-get install --no-install-recommends -y \
    pkg-config:i386 \
    gcc-multilib \
    g++-multilib \
    cmake \
    git \
    ninja-build \
    libsdl2-dev:i386 \
    libsdl2-mixer-dev:i386 \
    libpng-dev:i386 \
    libyaml-cpp-dev:i386
```

## Setting up the OpenLoco repository

In the desired directory, run:
```
$ git clone https://github.com/OpenLoco/OpenLoco.git
$ cd OpenLoco
$ mkdir build
$ cd build
```

## Compiling OpenLoco

To compile, we first need to invoke CMake. Normally, this is trivial, but on 64-bits Ubuntu, this currently involves telling it where the libraries reside. The following is correct for Ubuntu 18.04:

```
$ CXXFLAGS="-m32" cmake -G Ninja \
    -DCMAKE_BUILD_TYPE=release \
    -DOPENLOCO_USE_CCACHE=OFF \
    -DSDL2_DIR=/usr/lib/i386-linux-gnu/cmake/SDL2 \
    -DSDL2_MIXER_PATH=/usr/lib/i386-linux-gnu \
    -Dyaml-cpp_DIR=/usr/lib/i386-linux-gnu/cmake/yaml-cpp \
    -DPNG_LIBRARY=/usr/lib/i386-linux-gnu/libpng16.so \
    -DPNG_PNG_INCLUDE_DIR=/usr/include \
    -DZLIB_LIBRARY=/usr/lib/i386-linux-gnu/libz.so
```

Next, we can invoke Ninja to build!

```
$ ninja -j4
```

Here, `-j4` means we use four threads to build object files asynchronously.

## Running the game

Assuming the compilation process went successfully, just invoke:

```
$ ./openloco
```

You will be prompted to select the directory containing the original game files. Have fun!