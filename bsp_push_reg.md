> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_push_reg`**

### Summary

 ```C
int bsp_push_reg(const void* variable, const int nbytes)
```

Registers a new variable to the BSP system. Only one registration is allowed in any superstep, and a registration should always be followed by a call to [`bsp_sync`](bsp_sync).

The system maintains a stack of registered variables. Any variables defined in the same superstep are identified with eachother.

### Parameters

 * `variable`: The (local) memory location of the variable.
 * `nbytes`: The size of the variable in bytes.

### Returns

 *  An integer indicating whether the function finished executing correctly (0 on failure).

### Example

```C
int main(int argc, char** argv)
{
    int* a = (int*)0x4000;
    bsp_push_reg(a, sizeof(int));
    bsp_sync();
    ...
    bsp_end();

    return 0;
}
```