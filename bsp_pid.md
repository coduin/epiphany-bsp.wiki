> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_pid`**

### Summary

 ```C
int bsp_pid()
```

Obtain the identifier for the running core.

### Returns

 *  `pid`: An integer value representing the core number (or *p*rocessor *id*entifier).

### Example

```C
int main(int argc, char** argv)
{
    ...
    int p = bsp_pid();
    ...

    return 0;
}
```

This sets up the BSP system to run on all available cores.