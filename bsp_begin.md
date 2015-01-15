> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_begin`**

### Summary

 ```C
int bsp_begin(int nprocs)
```

Sets up the BSP system to run on `nprocs` cores.

### Parameters

 *  `nprocs`: An integer indicating the number of cores to run on.

### Returns

 *  `flag`: An integer indicating whether the function finished executing correctly.

### Example

```C
int main(int argc, char** argv)
{
    bsp_init("e_program.srec", argc, argv);
    bsp_begin(bsp_nprocs());
    ...
    return 0;
}
```

This sets up the BSP system to run on all available cores.