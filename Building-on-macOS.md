OpenLoco is currently only available in 32-bits. As a result of Apple only supporting 64-bits binaries nowadays, it is not possible to run OpenLoco as a native application on macOS 10.15 (Catalina) and newer. The following guide applies to macOS 10.13 (High Sierra).

## Prerequisites
To compile software, you will need the macOS 10.13 SDK. This is automatically installed with Xcode, or the *Xcode command-line tools*. Either can be installed by invoking `xcode-select` through the Terminal app.

## Building 
The following instructions are commands to run in Terminal.app.

First, let's clone the OpenLoco repository and navigate to it.
```sh
$ git clone https://github.com/OpenLoco/OpenLoco.git
$ cd OpenLoco
```
Now, let's fetch and extract the libraries the project depends on. We maintain bundles in the [OpenLoco/Dependencies](https://github.com/OpenLoco/Dependencies) repository.
```sh
$ curl -LfO https://github.com/OpenLoco/Dependencies/releases/download/v1.3.0/openloco.dependencies.macos.1.3.0.zip
$ unzip -q openloco.dependencies.macos.1.3.0.zip -d vcpkg
```
With that set up, we can create and configure our build directory.
```sh
$ mkdir build
$ cd build
$ cmake .. "-DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x86-osx
$ make -j$(getconf _NPROCESSORS_ONLN)
```

## Running
The build directory will now contain an `OpenLoco.app` bundle. You can open it through the command-line — or just through Finder. You can move it to a different directory if you prefer.
```sh
$ open OpenLoco.app
```
Please note that you will need an original copy of the Locomotion game files to run OpenLoco.
