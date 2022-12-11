Add to COMMON_FLAGS:

`-ggdb`

Because I like to be able to have decent bug reports.

Add a variable to `make.conf`:

`SYS_TGT_CPU=24`

We'll use this for constraining build parallelism"

```
MAKEOPTS="--jobs --load-average ${SYS_TGT_CPU}"
EMERGE_DEFAULT_OPTS="--jobs --load-average ${SYS_TGT_CPU}"
```


