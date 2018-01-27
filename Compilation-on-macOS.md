Compiling on macOS is handled by CMake (for now).

Since the game is still using original 32-bit routines, you will need 32-bit versions of libraries. Unfortunately, most homebrew formulae stopped providing support for these. However, you can install specific older versions:
```
$ brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/1f4301044f2da3bce90170ea74bac7ca707ff1b4/Formula/sdl2.rb --universal
$ brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/24faba1cb8baf5e76790e3ed1ab90c50eb4616c1/Formula/boost.rb --universal
```
