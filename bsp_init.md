> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_init`**

### Summary

 ```C
int bsp_init(const char* e_name,
             int argc,
             char **argv)
```

Initializes the BSP system. This function sets up all the BSP variables and loads the Epiphany BSP program to the coprocessor.

### Parameters

 *  `e_name`: A string containing the name of the eBSP program.
 *  `argc`: An integer containing the number of input arguments.
 *  `argv`: An array of strings containg the input flags.

### Returns

 *  An integer indicating whether the function finished executing correctly (0 on failure).

### Example

```C
int main(int argc, char** argv)
{
    bsp_init("e_program.srec", argc, argv);
    ...
    return 0;
}
```