# __How to Compile__

![windows](https://img.shields.io/badge/Microsoft-Windows-green?style=flat-square&logo=windows) ![macOS](https://img.shields.io/badge/Apple%20Inc.-MacOS-green?style=flat-square&logo=apple) ![linux](https://img.shields.io/badge/GNU-Linux-green?style=flat-square&logo=GNU)

Better choose the latest update of the interpreter. Download the source and build it! It's quite easy to build this interpreter.

__CAUTION__: If want to use the release zip/tar.gz file to build the interpreter, please read the [__Release Notes__](#release-notes) below to make sure this release file has no fatal bugs. There are some tips to fix the release manually.

![g++](https://img.shields.io/badge/GNU-g++-A42E2B?style=flat-square&logo=GNU)
![clang++](https://img.shields.io/badge/LLVM-clang++-262D3A?style=flat-square&logo=LLVM)
![vs](https://img.shields.io/badge/Visual_Studio-MSVC-5C2D91?style=flat-square&logo=visualstudio)

Use g++(`MinGW-w64`) or MSVC(`Visual Studio`) on __`Windows`__ platform. Download MinGW-w64 [__HERE__](https://www.mingw-w64.org/downloads/)(Visual Studio also has this).

> $(CXX) -std=c++11 -O3 main.cpp -o nasal.exe -fno-exceptions -static

Or use g++/clang++ on __`linux/macOS/Unix`__ platform (we suggest clang).

> $(CXX) -std=c++11 -O3 main.cpp -o nasal -fno-exceptions -ldl

Or using makefile,`mingw32-make` is __`Windows(MinGW-w64)`__ platform's `make`:

> mingw32-make nasal.exe
>
> mingw32-make.exe nasal.exe

on __`linux/macOS/Unix`__:

> make nasal

You could choose which compiler you want to use by add this after the command:

> CXX=clang++
>
> CXX=g++
>
> CXX=...

If you think `-O3` isn't that safe and stable, you could choose:

> make stable-release
>
> mingw32-make stable-release-mingw
