> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bp_begin`**

### Summary

 ```C
void co_write(int pid, void* src, off_t dst, int bytes);`
``

This writes data from the host processor to the co-processor. This can be useful for distributing initial data, or when dividing work between the host and the Epiphany.

### Parameters

 *  `pid`: The identifier of the receiving core.
 *  `src`: A pointer to the source of the data to write from.
 *  `dst`: The destination to write to, local to the receiving core. (e.g. `0x2000`)
 *  `bytes`: Amount of data to write in bytes.

### Example

```C
int main(int argc, char** argv)
{
    bsp_init("e_program.srec", argc, argv);
    bsp_begin(bsp_nprocs());

    int a = 12345;
    e_write(0, &a, (void*)0x2000, sizeof(int));

    ...

    return 0;
}
```

This sets up the BSP system to run on all available cores.