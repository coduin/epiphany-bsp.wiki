A minimal EBSP program consists of a host program which runs for example on the ARM processor of the Parallella, and an Epiphany program to run on the Epiphany cores. To start a new project we require three files:

    touch e_program.c host_program.c Makefile

The contents of the host program are as follows:

```C
#include <host_bsp.h>

int main(int argc, char** argv)
{
    bsp_init("e_program.srec", argc, argv);
    bsp_begin(bsp_nprocs());
    ebsp_spmd();
    bsp_end();

    int result;
    ebsp_read(0, (void*)0x4000, &result, sizeof(int));
    printf("%i\n", result);

    return 0;
}
```

For details on the functions we refer to the [API Reference](API-Reference). In short, we initialize the BSP system and run the Epiphany program on all cores. As an example we read an integer from the on-core memory of the core with processor id 0. The contents of a minimal Epiphany program look like this:

```C
#include <e_bsp.h>

int main(int argc, char** argv)
{
    bsp_begin();

    int* a = (int*)0x4000;
    (*a) = bsp_pid();

    bsp_end();

    return 0;
}
```

The result of this program should be a single `0`.

Finally the Makefile compiles the programs for the ARM and Epiphany architecture, and links it to the BSP library as well as to the ESDK. A complete example is given below

```Makefile
ESDK=${EPIPHANY_HOME}
ELDF=${ESDK}/bsps/current/fast.ldf

INCLUDES = \
		   -I../include\
		   -I${ESDK}/tools/host/include

LIBS = \
	 -L../bin/lib

HOST_LIBS = \
	 -L${ESDK}/tools/host/lib

E_LIBS = \
	 -L${ESDK}/tools/host/lib

HOST_LIB_NAMES = -lhost-bsp -le-hal -le-loader

E_LIB_NAMES = -le-bsp -le-lib

hello: bin/host_hello bin/e_hello.elf bin/e_hello.srec

bin/host_hello: hello/host_hello.c
	gcc $(INCLUDES) -o $@ $< $(LIBS) $(HOST_LIBS) $(HOST_LIB_NAMES)
	
bin/e_hello.elf: hello/e_hello.c
	e-gcc -T ${ELDF} $(INCLUDES) -o $@ $< $(LIBS) $(E_LIBS) $(E_LIB_NAMES)

bin/e_hello.srec: bin/e_hello.elf
	e-objcopy --srec-forceS3 --output-target srec $< $@
```
   