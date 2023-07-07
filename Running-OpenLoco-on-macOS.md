Currently, OpenLoco can run natively on Windows and Linux platforms. However, the game is currently tied to the 32-bit Intel x86 architecture. This presents a problem on modern versions of macOS, which have been 64-bit only for years. On top of that, Apple has moved away from the Intel platform to its own ARM-based CPU architecture.

A solution to this [has been found](https://github.com/OpenLoco/OpenLoco/pull/1600) by means of using the [Wine](https://www.winehq.org/) compatibility layer to run Windows apps on macOS. Recent versions of Wine are able to tap into macOS' Rosetta 2 system that runs Intel x86 binaries on modern Apple M1 CPUs and newer.

## Preparation

You will need:
* A copy of the Locomotion game files (installed; you can use [innoextract](https://constexpr.org/innoextract/) if you only have the setup file)
* A recent [Windows release of OpenLoco](https://github.com/OpenLoco/OpenLoco/releases)
* A recent version of the [Wineskin Winery](https://github.com/Gcenx/WineskinServer/releases/tag/V1.8.4)

## Creating an app bundle

Run the Wineskin Winery. First, we have to install a Wine engine, e.g. `WS11WineCX64Bit21.2.0`. Then, install a Wineskin wrapper, e.g. 
`Wineskin-2.9.1.1`.

Now, click 'Create New Blank Wrapper'. We suggest naming it `OpenLoco`. This will create a new wrapper in `/Users/you/Applications/Wineskin/OpenLoco.app`, but you can move it anywhere.

Next, open the Wineskin wrapper settings. You can do this by right clicking `OpenLoco.app` -> "Browse Contents" -> open Wineskin.app.

In the welcome window, click the 'Advanced'. There, choose the Configuration tab. Browse for the OpenLoco executable on your system. Save settings and close the wrapper settings window.

## Running OpenLoco

You should be all set now! Double click the OpenLoco.app bundle to get started. You should be prompted to "Select your locomotion install path". Browse to the right folder to see "OpenLoco: Starting for the first time..."

Enjoy!