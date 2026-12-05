# Design

## Goal

Teach `typecase`, `$OB`, and `is_eq` taking `$OB`, on a case where the type
really is unknown: call-outs of three unrelated kinds, and remarks, land in
one log.

The three kinds of call-out are adapted from the Factor track's
`bering-bearings`, which used them to teach generic words; here the
dispatch is written out by hand, which is what `typecase` is. The setting
is a yacht in the Sydney to Hobart.

## Learning objectives

- Declare a variable or argument as `$OB` and know what it can hold.
- Write a `typecase` with several arms and an `else`.
- Use the narrowed type inside an arm.
- Write `is_eq(other : $OB)` so that a class can promise `$IS_EQ`, and so
  that `=` against something of another class answers false.
- Answer a `$OB` from a routine, and compare it with `=` from the side
  whose `is_eq` takes `$OB`.
- Know that `$IS_LT{T}` and `$HASH` include `$IS_EQ`.

## Out of scope

- Supertyping (`>`), which would let `STR` join an abstract class of ours.
- The two-routine library idiom (`is_eq(SAME)` plus `is_eq($OB)` with
  `when SAME`), in about.md only.
- Writing `$IS_LT` or `$HASH`; the introduction says they include `$IS_EQ`,
  which is the surprise worth heading off.

## Concepts

- `typecase`

## Prerequisites

- `abstract-classes`: `$` types, conforming, and dispatch, which the
  introduction contrasts with `typecase`.
- `immutable-classes`: `is_eq` taking `SAME`, which this extends. `POINT`
  is immutable.
- `math-functions`: `sin`, `cos` and `FLTD::pi` for the polar call-outs.

## Why typecase and not dispatch here

The concept page says a `typecase` over classes you own is usually a routine
that belongs in their abstract class. The exercise has to be on the right
side of that line:

- `is_eq` takes `$OB` because `$IS_EQ` says so. There is no choice.
- The log holds remarks as `STR`, and `STR` cannot be given a `plot`.

`add_bearings` is there to show the other half: once `plot` does the
asking, callers need no `typecase` of their own.

## Notes on the tests

- Expected points are the default `FLTD` string form, as in Cricket Oval.
  Test angles avoid putting a component at a multiple of 90 degrees through
  `sin` or `cos`, which would answer something like `6.12323e-16` instead of
  `0`. Bearings 0 and 30 are fine: `sin 0` is exactly 0, and `10 * sin 30°`
  prints as `5`.
- `STR` has no `is_eq` taking `$OB`, so `"swell" = flipped("swell")` does not
  compile. The test checks a flipped remark with a `typecase` helper.
- `FLTD::mod` fails in the C compile step with this compiler ("too few
  arguments to function"), so the exemplar and hints use a subtraction for
  the bearing that passes 360.

## Analyzer

None yet. Worth catching: a `typecase` in `add_bearings`, which passes every
test and repeats what `plot` already does.
