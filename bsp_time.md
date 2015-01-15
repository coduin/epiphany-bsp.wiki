

> [Wiki](Home) ▸ [API Reference](API Reference) ▸ **`bsp_time`**

### Summary

 ```C
float bsp_time()
```

Obtain the elapsed wall time in seconds.

### Returns

 *  `time`: A floating point value representing the elapsed wall time.

### Example

```C
int main(int argc, char** argv)
{
    ...
    float t1 = bsp_time();
    ...
    float t2 = bsp_time();
    float dt = t2 - t1;

    return 0;
}
```