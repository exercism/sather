# Design

## Goal

Introduce array portions: a reference class that includes `AREF{T}` gets fixed attributes and an array in one object, sized once by `new(n)`.

A hoist of signal flags fits the idea exactly.
It belongs to a ship (an attribute), it is a row of flags (the array portion), and the number of flags is settled when it is made up and does not change.

## Learning objectives

- Give a class an array portion with `include AREF{T}`.
- Make an object with `new(n)` and set its attributes.
- Use `asize`, `[i]` and `[i] := v`, from outside the class and inside it.
- Iterate the array portion with `aelt!`.
- Know that the size never changes after `new(n)`.

## Out of scope

- Renaming AREF's routines and `private include AREF{T}`, which are in about.md only.
- A constant `asize`, and `AVAL{T}` for immutable classes, in about.md only.
- The other AREF iters and routines (`aind!`, `aset!`, `aclear`, `acopy`).

## Concepts

- `array-portions`

## Prerequisites

- `arrays`: indexing, `.size`, positions from `0`, and a size that never changes.
- `classes-with-state`: `attr`, `create`, `new`, `SAME`.
- `code-inclusion`: what `include` does.

`message` also uses `FSTR` from `string-builders`, which is taught well before this exercise.

## Placement

Last in the syllabus, after `bits`.
Nothing depends on it, and a student who never meets it writes correct programs with an `ARRAY` attribute instead.

## Task 1 and compiling

The stub leaves out the `include`, because writing it is the lesson.
Until task 1 adds it, the tests' `asize` and `[i]` do not compile, so the exercise is accretive via task 1, as `circus-acts` is.

## Analyzer

None yet.
Worth catching: `spell` calling `new` itself instead of `create`, and `message` using `+` on a `STR` in a loop instead of an `FSTR`.
