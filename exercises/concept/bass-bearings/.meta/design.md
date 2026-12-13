# Design

## Goal

Teach `typecase`, `$OB`, and `is_eq` taking `$OB`, on a case where the type really is unknown: call-outs of three unrelated kinds, and remarks, land in one log.

The three kinds of call-out are adapted from the Factor track's `bering-bearings`, which used them to teach generic words; here the dispatch is written out by hand, which is what `typecase` is.
The setting is a yacht in the Sydney to Hobart.

Every call-out carries a distance in nautical miles, the radio's included, so nothing on the chart is an arbitrary one mile.
`CARDINAL` still differs from `POLAR`: a `case` on a compass point instead of sine and cosine.

## Learning objectives

- Declare a variable or argument as `$OB` and know what it can hold.
- Write a `typecase` with several arms and an `else`.
- Use the narrowed type inside an arm.
- Write `is_eq(other : $OB)` so that a class can promise `$IS_EQ`, and so that `=` against something of another class answers false.
- Answer a `$OB` from a routine, and compare it with `=` from the side whose `is_eq` takes `$OB`.
- Know that `$IS_LT{T}` includes `$IS_EQ`.

## Out of scope

- Supertyping (`>`), which would let `STR` join an abstract class of ours.
- The two-routine library idiom (`is_eq(SAME)` plus `is_eq($OB)` with `when SAME`), in about.md only.
- Writing `$IS_LT`; the introduction says it includes `$IS_EQ`, which is the surprise worth heading off.
- `$HASH`, which also includes `$IS_EQ`, is left out of the docs entirely.
  A full example needs `hash : INT` and its contract (equal objects have equal hashes), a separate idea from `typecase`.
  It belongs to `hash-functions`, where a class of the student's own becomes an `FMAP` or `FSET` key, building on the `is_eq(other : $OB)` taught here.

## Concepts

- `typecase`

## Prerequisites

- `abstract-classes`: `$` types, conforming, and dispatch, which the introduction contrasts with `typecase`.
- `immutable-classes`: `is_eq` taking `SAME`, which this extends.
  `POINT` is immutable.
- `math-functions`: `sin`, `cos` and `FLTD::pi` for the polar call-outs.
- `generic-classes`: the introduction shows `$IS_LT{T}`, an abstract class with a type parameter.

## Why typecase and not dispatch here

The concept page says a `typecase` over classes you own is usually a routine that belongs in their abstract class.
The exercise has to be on the right side of that line:

- `is_eq` takes `$OB` because `$IS_EQ` says so.
  There is no choice.
- The log holds remarks as `STR`, and `STR` cannot be given a `plot`.

`add_bearings` is there to show the other half: once `plot` does the asking, callers need no `typecase` of their own.

## Notes on the tests

- Expected points are the default `FLTD` string form, as in Cricket Oval.
  Test angles avoid putting a component at a multiple of 90 degrees through `sin` or `cos`, which would answer something like `6.12323e-16` instead of `0`.
  Bearings 0 and 30 are fine: `sin 0` is exactly 0, and `10 * sin 30°` prints as `5`.
- `STR` has no `is_eq` taking `$OB`, so `"swell" = flipped("swell")` does not compile.
  The test checks a flipped remark with a `typecase` helper.
- The exemplar and hints use `FLTD::mod`, taught in `math-functions`, for the bearing that passes 360.
  No test flips a negative bearing, where `mod` would answer a negative one.

## Analyzer

None yet.
Worth catching: a `typecase` in `add_bearings`, which passes every test and repeats what `plot` already does.
