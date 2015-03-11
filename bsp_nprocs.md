> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_nprocs`**

### Summary

 ```C
int bsp_nprocs()
```

Obtain the number of processors.

If called on the **host**, before `bsp_begin` is called, this will represent the number of cores that are available for use. Otherwise, both on the **host** and **coprocessor** this function returns the number of cores currently in use by the BSP program.

### Returns

 *  `nprocs`: An integer value representing the number of cores. 

### Example

```C
int main(int argc, char** argv)
{
    ...
    int n = bsp_nprocs();
    ...

    return 0;
}
```