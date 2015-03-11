This document tries to take away any confusion about the different types of memory available on the epiphany and explain all the terminology.

An epiphany core is sometimes referred to as a **mesh node** since the network of cores is called a **mesh network**.

# Memory Types
The epiphany cores have access to two types of memory.
Both types can be accessed directly (i.e. dereferencing a pointer).

## Internal memory
**Size**: 32KB (`0x8000`) per core

Location in address space:
* `0x00000000 - 0x00007fff` when a core is referring to its own memory
* `0x???00000 - 0x???07fff` when referring to the memory of any other core. The `???` indicate the core, see the Epiphany Architecture Reference for how exactly.

Terminology:
* Internal memory
* eCore memory
* SRAM or Static RAM. Not to be confused with Shared memory.

Usage:
* Program code, starting at lower addresses 
* Program data (global variables), starting at lower addresses after code
* Stack (local variables), starting at `0x8000` expanding downwards

## External memory
**Size**: 32 MB (`0x02000000`)

Location in address space:
* `0x8e000000` - `0x8fffffff`

Terminology:
* External memory
* Shared memory
* DRAM or Dynamic RAM
* SDRAM or Shared DRAM

Usage:
> Note that some of the following information depends on the linker script that is being used. The information below is valid when using the `fast.ldf` linkerscript.

*   **Location**: `0x8e000000 - 0x8effffff`

    **Size**:`0x01000000` (16 MB)

    **Contents**: newlib (the C library, with code, data, stack)

*   **Location**: `0x8f000000 - 0x8fffffff`

    **Size**:`0x01000000` (16 MB)

    **Contents**:

    *   **Location**:  `0x8f000000 - 0x8f7fffff`

        **Size**: `0x00800000` (8 MB)

        **Section label**: `shared_dram` (see below for section info)

        **Contents**: used by the `e_shm_xxx` functions of the ESDK

        **Extra info**: because of a bug, `malloc` returns addresses from this region which
causes this region to be corrupted if one uses any C function that uses malloc internally.

    *   **Location**:  `0x8f800000 - 0x8fffffff`

        **Size**: `0x00800000` (8 MB)

        **Section label**: `heap_dram` (see below for section info)

        **Contents**: is meant to be divided in 512KB for each core (`16 * 512KB = 8MB`) and then used for `malloc` but this does **not** currently work. Instead `malloc` returns addresses from `shared_dram`

# Using the memory
All types of memory can be accessed directly by for example dereferencing a pointer to an address.
If one does not want to hardcode addresses, **section labels** can be used to put data in certain sections.
In the following example, `my_char` is stored in internal memory, `my_integer` is stored in the section at `0x8f000000` and `my_float` is stored in the section at `0x8f800000`.

> `char my_char;`
>
> `int my_integer SECTION("shared_dram");`
>
> `float my_float SECTION("heap_dram");`

# DMA engine
TODO

# Memory speed
TODO
