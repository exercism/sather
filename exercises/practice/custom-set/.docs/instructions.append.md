# Instructions append

## Any type

`CUSTOM_SET{T}` holds elements of any type.
The tests use it with `INT`, `STR`, `CHAR` and `FLTD`, so nothing in it may depend on what `T` is.

```sather
numbers ::= #CUSTOM_SET{INT}(|1, 2, 3|);
animals ::= #CUSTOM_SET{STR}(|"emu", "wombat"|);
```

`create` takes an array of the elements to start with, which may be empty and may hold repeats.

## The routines

| Routine | Answers |
| --- | --- |
| `is_empty` | whether the set has no elements |
| `contains(element)` | whether the element is in the set |
| `is_subset_of(other)` | whether every element of this set is in the other |
| `is_disjoint_from(other)` | whether the two sets share no element |
| `is_eq(other)` | whether the two sets hold the same elements, so that `=` compares sets |
| `intersection(other)` | a new set of the elements in both |
| `difference(other)` | a new set of the elements in this set and not the other |
| `union(other)` | a new set of the elements in either |

`add(element)` changes the set it is called on and answers nothing.

## Without the library

Keep the elements in an array or a list of your own, rather than in an `FSET`.
`ARRAY{T}` and `FLIST{T}` both have a `has` routine that compares elements of any type.
