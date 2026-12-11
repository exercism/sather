# Instructions append

## Any type

`STRAIN{T}` works on an array of any type.
The tests use it with `INT`, `STR`, `ARRAY{INT}`, `FLTD`, `CHAR` and `BOOL`, so nothing in it may depend on what `T` is.

```sather
STRAIN{INT}::keep(numbers, bind(odd(_)))
STRAIN{STR}::discard(words, bind(starts_with_z(_)))
```

The predicate is a bound routine that takes one `T` and answers a `BOOL`.

## Without the library

Write `keep` and `discard` yourself, rather than calling `ARRAY`'s own filtering routines.
