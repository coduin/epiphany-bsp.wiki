> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_sync`**

### Summary

 ```C
int bsp_sync()
```

Denotes the end of a superstep and resolves all outstanding communication and registration. Serves as a blocking barrier which halts executions until all cores are finished with the current superstep.

### Returns

 *  An integer indicating whether the function finished executing correctly (0 on failure).

### Example

```C
int main(int argc, char** argv)
{
    ...
    bsp_push_reg(a, sizeof(int));
    bsp_sync();
    ...
    return 0;
}
```