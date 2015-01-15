> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`ebsp_spmd`**

### Summary

 ```C
int ebsp_spmd()
```

Starts the EBSP program on the initialized cores.

### Returns

 *  `flag`: An integer indicating whether the function finished executing correctly.

### Example

```C
int main(int argc, char** argv)
{
    bsp_init("e_program.srec", argc, argv);
    bsp_begin(bsp_nprocs());
    ebsp_spmd();
    bsp_end();

    return 0;
}
```