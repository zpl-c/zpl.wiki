# How to compile
This page assumes you are familiar with your development environment.

## Windows (MSVC)
1. Make sure you have the latest version of Visual Studio installed
2. Load your development environment using `vcvarsall.bat` file:
`call "C:\Program Files (x86)\2017\Community\VC\Auxiliary\Build\vcvarsall.bat" x64 1> NUL`
3. In your build script, add `zpl\include` to your include path
4. Continue using General path

## Mac OS
TBD

## GNU/Linux (Arch Linux)
1. Make sure you have the latest version of gcc installed.
2. In your build script, add `zpl\include` to your include path
3. Make sure you specify the correct standard, ZPL needs C99 at minimum.
4. Link against `m` and `ld`
5. Enable `pthread`

Example flags:
`-std=c99 -Wno-attributes -pthread -lm -ldl`

## General
1. At this point, include the requested library and follow library's header for further instructions.
2. Please refer to wiki for a more detailed documentation of the library.