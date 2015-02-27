(These notes are specifically for a 16-core Epiphany Parallella development board, instructions for other devices will become available as they are released)

Before installing the EBSP library make sure you have set up the Epiphany SDK (see [parallella.org -> software](http://www.parallella.org)), and that common developer tools (in particular `gcc` and `make`) are installed.

Next clone the repository on the device:

    git clone https://www.github.com/buurlage-wits/epiphany-bsp.git

And change directory

    cd epiphany-bsp

To build the library run

    mkdir bin bin/host bin/lib bin/e
    make

To see the examples run

    cd examples
    mkdir bin
    make
    ./bin/host_hello




