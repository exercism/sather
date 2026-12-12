# Design

## Goal

Introduce `shared`: an attribute kept once for the class, which every object and every class-level call reads and changes.

## Learning objectives

- Declare a `shared` attribute beside the `attr`s, and say which of the two a value should be.
- Read and change a shared attribute from a routine called on the class and from a routine called on an object.
- See that a change to a shared attribute shows in objects made earlier.
- Know that shared state outlives every object, and write the routine that puts it back.

## Out of scope

- `private shared` and `readonly shared`, in the concept page only.
  Neither `private` nor `readonly` is in the `classes-with-state` introduction, so the stub and exemplar use plain `shared`, as Scoreboard uses plain `attr`.
- A starting value on the declaration, which the introduction shows.
  `reset` has to set the camp's name anyway, so the exemplar does not use one.
- Shared arrays and other shared objects, in the concept page only.
- `const`, taught in `classes-with-state` and contrasted in the introduction.

## Concepts

- `shared-attributes`

## Prerequisites

- `classes-with-state`

## Why reset is task 1

Shared state carries over from one group of tests to the next, so every group starts with `BADGE::reset;`.
A raise ends the run, so `reset` has to work before anything else can be tested.
That leaves task 1 with little to check: `issued` after `reset` is zero, which `return 0;` passes.
Task 2's tests are where `reset` and `issued` are really examined.

## Notes on the tests

- Each group makes its own badges after its own `reset`, and no group depends on the count another left behind.
- Task 2 checks that a badge from before a `reset` keeps its number: the one place an `attr` and a `shared` are seen to differ in a single test.
- `is_latest` compares a badge's number with the count, so a badge from before a `reset` can match a count from after it.
  No test asks about one.

## Analyzer

None yet.
Worth catching: a starting value such as `shared camp : STR := "Mystery Camp";` with a `reset` that sets only the count, which passes task 1 and fails task 3's last test; and `reset` making a badge, or any routine keeping the count in an `attr`.
