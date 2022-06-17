# __How to Compile__

Better choose the latest update of the interpreter.
Download the source and build it! It's quite easy to build this interpreter.

__CAUTION__: If want to use the release zip/tar.gz file to build the interpreter, please read the [__Release Notes__](#release-notes) below to make sure this release file has no fatal bugs. There are some tips to fix the release manually.

[![please use MinGW](https://www.mingw-w64.org/header.svg)](https://www.mingw-w64.org/)

__PLEASE USE MINGW ON WINDOWS!__

![g++](https://img.shields.io/badge/GNU-g++-A42E2B?style=flat-square&logo=GNU)

Use g++ on __`Windows`__(`MinGW-w64`) platform. Download MinGW-w64 [__HERE__](https://www.mingw-w64.org/downloads/). (otherwise don't blame me for not reminding YOU 👿 )

> g++ -std=c++11 -O3 main.cpp -o nasal.exe -fno-exceptions -static

![g++](https://img.shields.io/badge/GNU-g++-A42E2B?style=flat-square&logo=GNU)
![clang++](https://img.shields.io/badge/LLVM-clang++-262D3A?style=flat-square&logo=LLVM)

Or use g++/clang++ on __`linux/macOS/Unix`__ platform.

> [cpp compiler] -std=c++11 -O3 main.cpp -o nasal -fno-exceptions -ldl

Or using makefile,`mingw32-make` is __`Windows(MinGW-w64)`__ platform's `make`:

> mingw32-make nasal.exe
>
> mingw32-make.exe nasal.exe

on __`linux/macOS/Unix`__:

> make nasal
