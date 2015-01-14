# Installation

## Prebuild Binaries

We offer prebuild binaries for Windows and Packages for a variety of Linux distributions. See the [Download section](https://scrm.github.io) for details.

## Compilation
To compile _scrm_ from its sources, first download and extract the tar archive. You can install it on UNIX compatible systems using the usual

    ./configure
    make
    
This will generate a binary called `scrm`. If you want to do a system wide installation, you can add a 

    make install

with superuser privileges. scrm is tested against `gcc 4.8` and `clang 3.4`, and should also work with newer versions of both compilers. It has no other dependency requirements. 

If you wish to maximize the performance of `scrm`, we recommend to use `gcc 4.9` with compilation options `-O3 -march=native`, i.e. use 

    CXX='g++' CXXFLAGS='-O3 -march=native' ./configure

instead of the `configure` command above. Be aware that the resulting binary may not work on computers different from the one it was compiled on.