# __How to Compile__

Better choose the latest update of the interpreter.

Download the source and build it! It's quite easy to build this interpreter.

__CAUTION__: If want to use the release zip/tar.gz file to build the interpreter, please read the [__Release Notes__](#release-notes) below to make sure this release file has no fatal bugs. There are some tips to fix the release manually.

Also remember to use g++ or clang++. (`mingw-w64` in __`Windows`__)

> [cpp compiler] -std=c++11 -O3 main.cpp -o nasal.exe -fno-exceptions -static

Or use this in __`linux/macOS/Unix`__

> [cpp compiler] -std=c++11 -O3 main.cpp -o nasal -fno-exceptions -ldl

Or using makefile,`mingw32-make` is __`Windows(MinGW-w64)`__ platform's `make`:

> mingw32-make nasal.exe
>
> mingw32-make.exe nasal.exe

in __`linux/macOS/Unix`__:

> make nasal
