# Design

## Goal

Introduce `FMAP` and `FSET`, keyed lookup, and the functional insert that answers a new container.

## Learning objectives

- Declare and use `FMAP{K,T}` and `FSET{T}`.
- Look up with `get`, and check with `has_ind` first.
- Assign the result of `insert` back, and stop using the old name.
- Know that `get` on a missing key answers an empty value rather than failing.
- Use a set to collect values without repeats.
- Take a `copy` before changing a map whose original has to survive.

## Out of scope

- `HMAP` and `HSET`, mentioned in the concept page.
  Meeting the functional ones first makes the assign-back rule the default habit.
- Set combination — `union`, `intersect` — which is a second idea and would make this two exercises.
- `copy` followed by `insert`.
  Task 6 uses `delete` because a forgotten `copy` then fails one test cleanly: `delete` always changes the original in place.
  `insert` on the original may instead grow the map and destroy the old one, and the next use of it aborts the whole run.
- Ordering.
  Nothing here may depend on the order of a walk, which is why task 5 answers a set rather than an array.

## Concepts

- `maps-and-sets`

## Prerequisites

- `case-statements`

## Analyzer

None yet.
Task 6 without `copy` fails its tests.
Two worth catching: `guide.insert(...)` written without using the answer, and task 2 fetching before asking — which passes every test here, because a void habitat only fails once something tries to use it.
