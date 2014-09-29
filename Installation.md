# Installation

## Compile on UNIX compatible systems

Once you have downloaded and extracted the tar archive, you can install it on UNIX compatible systems using the usual

    ./configure
    make
    
This will generate a binary called `scrm`. If you want to do a system wide installation, you can add a 

    make install

with superuser privileges. scrm is tested against `gcc 4.6.3` and `clang 3.4`, and should also work with newer versions of both compilers.

## Cross-Compile for Windows

Working example on Arch Linux. You need to install `mingw-w64`.

    CXX=i686-w64-mingw32-g++ CXXFLAGS='-O3' LDFLAGS='-static-libgcc -static -lpthread' ./configure --host=i686-w64-mingw32
    make

should create an 64bit binary that works on windows.