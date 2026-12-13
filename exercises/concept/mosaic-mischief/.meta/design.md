# Design

## Goal

Make a class of the student's own work as an `FMAP` key and an `FSET` element: promise `$HASH`, write `hash : INT`, and keep it in step with `is_eq(other : $OB)`.
It is the parallel of promising `$IS_LT{T}` in `sorting`.

A position in a grid is the plainest key there is.
It has two parts, so the hash has to combine them, and swapping the parts gives a different position, which is where a careless hash fails.

## Learning objectives

- Know why a map needs a hash, and that a new object is a different key until the class says otherwise.
- Mark a class `< $HASH` and write `hash : INT`.
- Know that `$HASH` includes `$IS_EQ`, and write `is_eq(other : $OB)` to match.
- Keep the rule: equal objects have equal hashes.
- Combine two parts so that swapped parts do not collide.
- Use the class as an `FMAP` key and an `FSET` element.

## Out of scope

- Combining the library's hashes with `mtimes` and `mplus`, in about.md only.
  Plain `*` and `+` overflow on large hashes in a checked build, so the exercise keeps to small numbers.
- Keys that change while in a container, and immutable classes as keys, in about.md only.
- Writing a hash table.

## Concepts

- `hash-functions`

## Prerequisites

- `maps-and-sets`: `FMAP`, `FSET`, `insert`, `get`, `has_ind`, `has`, `size`.
- `typecase`: `$IS_EQ` and `is_eq(other : $OB)`.
- `sorting`: a class promising `$IS_LT{T}`, which the introduction compares this with.
- `contracts`: the `pre` on `TILE::create` in the stub.

## Why the tests steal so many tiles

An `FSET` of five elements or fewer compares them one by one and never calls `hash`.
Task 4 steals eight distinct tiles so that the set does hash, and a wrong `hash` or a missing `< $HASH` shows.
An `FMAP` hashes from the first key, so task 3 needs no such care.

## The stub

`TILE` is given its attributes and `create`, and `MOSAIC` its two containers and `create`, so that every task is about hashing.
The stub leaves `< $HASH` off `TILE`, because writing it is part of task 2.
Without it the program still compiles: the library ignores `is_eq` and `hash` and compares tiles by identity, so tasks 3 and 4 fail until it is there.

## Analyzer

None yet.
Worth catching: a `hash` that ignores one attribute or answers a constant, which obeys the rule but fails the sixteen-hashes test, and an `is_eq` that takes `SAME`.
