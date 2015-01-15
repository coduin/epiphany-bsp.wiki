> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_end`**

### Summary

 ```C
int bsp_end()
```

Finalizes the BSP program and the connection to the Epiphany core, and cleans up the system.

### Returns

 *  `flag`: An integer indicating whether the function finished executing correctly.

### Example

```C
int main(int argc, char** argv)
{
    bsp_init("e_program.srec", argc, argv);
    bsp_begin(bsp_nprocs());
    ...
    bsp_end();

    return 0;
}
```