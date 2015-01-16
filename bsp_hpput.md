> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_hpput`**

### Summary

 ```C
void bsp_hpput(int pid,
               const void *src,
               void *dst,
               int offset,
               int nbytes)
```

Unbuffered variant of `bsp_put`. This writes data to a remote processor from a local source, and is executed immediately.

### Parameters

 * `pid`: The id of the receiving core.
 * `src`: The (local) memory location of the data to write.
 * `dst`: The (local) memory location of the variable to write to. This variable should have been registered through `bsp_push_reg`.
 * `offset`: The offset relative to the remote memory location of the variable.
 * `nbytes`: The number of bytes to write.


### Example

```C
int main(int argc, char** argv)
{
    bsp_begin();
    int s = bsp_pid();
    int n = bsp_nprocs();

    int* a = (int*)0x4000;
    bsp_push_reg(a, sizeof(int));
    bsp_sync();

    int data = s * s;
    bsp_hpput((s + 1) % n, &data, (void*)0x4000), 0, sizeof(int));

    ...

    bsp_end();

    return 0;
}
```

Writes `s * s` to the variable `a` on the 'next' core.