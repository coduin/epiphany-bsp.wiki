> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`ebsp_read`**

### Summary

 ```C
void ebsp_read(int pid, void* src, void* dst, int nbytes);
```

This writes data from the host processor to the co-processor. This can be useful for distributing initial data, or when dividing work between the host and the Epiphany.

### Parameters

 *  `pid`: The identifier of the sending core.
 *  `src`: The destination to write from, local to the sending core. (e.g. `0x2000`)
 *  `dst`: Memory buffer to write to, local to the host.
 *  `nbytes`: Amount of data to read in bytes.

### Example

```C
int main(int argc, char** argv)
{
    bsp_init("e_program.srec", argc, argv);
    bsp_begin(bsp_nprocs());

    int a;
    ebsp_read(0, (void*)0x2000, &a, sizeof(int));

    ...

    return 0;
}
```