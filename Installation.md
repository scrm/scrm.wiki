# Installation

Once you have downloaded and extracted the tar archive, you can install it on UNIX compatible systems using the usual

    ./configure
    make
    
This will generate a binary called `scrm`. If you want to do a system wide installation, you can add a 

    make install

with superuser privileges. scrm is tested against `gcc 4.6.3` and `clang 3.4`, and should also work with newer versions of both compilers.
