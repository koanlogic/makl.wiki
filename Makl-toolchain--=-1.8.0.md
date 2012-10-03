
### Cross-compilation with MaKL (for MaKL ver >= 1.8.0 )

Lets create a simple project and compile it for both Linux on ARM and Linux on MIPS.

Create an empty dir, run ‘makl-new prog’ and change the Makefile to:

    include common.mk
    PROG = t
    SRCS = main.c
    include prog.mk

And the main.c:

    #include <stdio.h>
    int main()
    {
        printf("hello\n");
        return 0;
    }

Run `makl` to compile the program for your host system (i.e. the computer you’re working on).

    $ makl
     ...
    $ ./t
    hello

Now we need to tell MaKL that we want to cross-compile our project for ARM and MIPS (both toolchains are already in the MaKL package):

    $ makl-tc --makl-etc=`pwd`/makl-etc-arm --makl-tc=linux-arm --makl-shlib=null
    $ makl-tc --makl-etc=`pwd`/makl-etc-mips --makl-tc=linux-mips --makl-shlib=null

After such commands the makl-etc-arm and makl-etc-mips dirs will contain everything MaKL needs to properly cross-compile the whole project.

To select the right toolchain (arm or mips) we just have to set the MAKL_ETC variable to point to one of the dirs created by makl-tc:

    $ export MAKL_ETC=`pwd`/makl-etc-arm
    $ makl
    arm-linux-gcc -pipe   -c -o main.o main.c
    arm-linux-gcc -pipe -o t main.o  -Wl,--start-group  -Wl,--end-group 

To compile for MIPS just set MAKL_ETC to \`pwd\`/makl-etc-mips.

That’s it! For more info try man makl-tc.
