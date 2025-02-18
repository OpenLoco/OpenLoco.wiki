Currently, OpenLoco can run natively on Windows and Linux platforms. However, the game is currently tied to the 32-bit Intel x86 architecture. This presents a problem on modern versions of macOS, which have been 64-bit only for years. On top of that, Apple has moved away from the Intel platform to its own ARM-based CPU architecture.

A solution to this [has been found](https://github.com/OpenLoco/OpenLoco/pull/1600) by means of using the [Wine](https://www.winehq.org/) compatibility layer to run Windows apps on macOS. Recent versions of Wine are able to tap into macOS' Rosetta 2 system that runs Intel x86 binaries on modern Apple M1 CPUs and newer.

## Preparation

You will need:
* A copy of the Locomotion game files (installed; you can use [innoextract](https://constexpr.org/innoextract/) if you only have the setup file)
* A recent [Windows release of OpenLoco](https://github.com/OpenLoco/OpenLoco/releases)
* Wine, this can be installed using Brew (package manager of Mac OS)

## Running OpenLoco.exe

Once Wine is installed you should be able to run openLoco.exe from a terminal window either by using cd to navigate to your OpenLoco folder or using the full path to the exe, for example:

`wine /Volumes/Macintosh\ HD/Users/YOUR_USER/Applications/OpenLoco-v25.01-Win32/OpenLoco.exe`

Once running the game will ask for the location of the original Locomotion game files. 


Enjoy!