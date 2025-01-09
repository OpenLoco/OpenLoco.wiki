OpenLoco is currently only available in 32-bit. This guide assumes that you are using Arch Linux on the x86-64 (64-bit Intel/AMD) architecture. Following the guide should get you a working version of the game.

## Installing prerequisites
First, we'll ensure support for the i386 architecture (32-bit Intel) by enabling multilib. Edit /etc/pacman.conf and find:
```sh
#[multilib]
#Include = /etc/pacman.d/mirrorlist
```
If there are #'s in front of these specific lines, remove them, save the file and run `sudo pacman -Sy` to update the pacman database. Now, install dependencies:
```sh
$ sudo pacman -S pkg-config gcc-multilib cmake git ninja lib32-openal lib32-sdl2 lib32-libpng ccache
```
lib32-gtest doesn't exist in pacman repositories, so you have to pull it from the AUR via an AUR helper such as paru:
```sh
$ paru -S lib32-gtest
```
Alternatively you can compile it from source:
```sh
$ git clone https://github.com/google/googletest.git
$ cd googletest
```
Now list all versions you can change to:
```sh 
$ git tag
```
Switch to a stable version such as v1.14.0 with:
```sh
$ git checkout v1.14.0
```
To compile and install gtest for 32-bit, run:
```sh
$ mkdir build && cd build
$ cmake -DCMAKE_CXX_FLAGS=-m32 ..
$ make
$ sudo make install
```
## Setting up the OpenLoco repository
Download the repository:
```sh
$ git clone --recursive https://github.com/OpenLoco/OpenLoco.git
$ cd OpenLoco
```
This is an active project, meaning the current version you download from github will probably have bugs and untested features. So I recommend changing to a stable version. See all versions with:
```sh
$ git tag
```
Change to a stable version such as v24.06:
```sh
$ git checkout v24.06
```
## Compiling OpenLoco

Create a build directory in the root of the repository:
```sh
$ cd OpenLoco
$ mkdir build && cd build
```
To compile, we need to invoke CMake. Normally, this is trivial, but on 64-bits Arch Linux, this currently involves telling it to specifically look in /usr/lib32:
```sh
$ CXXFLAGS="-m32" cmake .. -G Ninja \
    -DCMAKE_BUILD_TYPE=release \
    -DOPENLOCO_USE_CCACHE=OFF \
    -DSDL2_DIR=/usr/lib32/cmake/SDL2 \
    -DPNG_LIBRARY=/usr/lib32/libpng16.so \
    -DPNG_PNG_INCLUDE_DIR=/usr/include \
    -DZLIB_LIBRARY=/usr/lib32/libz.so \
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
