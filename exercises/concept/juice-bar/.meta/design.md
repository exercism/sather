# Design

## Goal

Introduce partial classes and `stub`: code written only to be included, which states what each including class must supply.
`troupe-routines` included complete classes; this is the mixin side of `include`, and how the library builds families of classes such as the bags.

## Learning objectives

- Write routines in a partial class that call its stubs.
- Include a partial class and supply only its stubs.
- Write a partial class with stubs of its own.
- Mix two partial classes into one class, with a stub of one met by a routine of the other.

## Out of scope

- Combining a partial class with `< $ABSTRACT`, which the concept page shows.
- Attributes in a partial class, and partial classes that include partial classes, which the concept page mentions.
- Renaming within an include, already covered by `troupe-routines`.

## Concepts

- `partial-classes`

## Prerequisites

- `code-inclusion`

## Analyzer

None yet.
Worth catching:

- `CUP` without its stubs.
  When a partial class calls a routine it does not declare, `sacomp` reports "No match for the internal call" and exits non-zero, but still writes the executable, and the test runner judges by the executable, so the tests pass anyway.
- `GREEN_GIANT` or `TROPICAL` keeping a `fruit_count` or `menu_line` of its own instead of the one from `BLEND`.
- `menu_line` counting the fruits again instead of calling `fruit_count`.
