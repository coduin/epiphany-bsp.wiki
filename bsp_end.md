> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_end`**

### Summary

 ```C
int bsp_end()
```

- On the host: Finalizes the BSP program and the connection to the Epiphany core, and cleans up the system.
- On the coprocessor: Performs a `bsp_sync()` and finishes execution.


### Returns

 *  An integer indicating whether the function finished executing correctly (0 on failure).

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

Will finalize the system after `ebsp_spmd` returns, which is precisely when `bsp_end` has been called on every core.