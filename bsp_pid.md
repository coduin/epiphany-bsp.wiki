> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_pid`**

### Summary

 ```C
int bsp_pid()
```

Obtain the identifier for the running core. The identifier is an integer between 0 and `bsp_nprocs()-1` (inclusive)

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