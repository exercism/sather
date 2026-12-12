# Hints

## General

- A partial class is never used on its own: the tests reach `BLEND` and `CUP` only through the drinks that include them.
- A `stub` line is a signature followed by `;`, with no `is` and no body.

## 1. The blend

- The routines in `BLEND` can call `name` and `fruits` because the stubs declare them.
- An array knows its own `size`.
- `menu_line` should call `fruit_count`, not count again.
- A string will take a number added on, so a line that starts with `name` needs no `.str`.

## 2. The green giant

- One `include` and the two stubs, and nothing else.
- The placeholder `fruit_count` and `menu_line` go: they come from `BLEND` now.
  A routine left in the class would quietly win over the included one.

## 3. The cup

- `CUP` needs `fruit_count` to work out a price, and does not have one of its own, so it declares it as a stub.
- `TROPICAL` has two `include` lines, one for each partial class.
- The compiler tells you if `TROPICAL` leaves a stub unmet: it names the class and the routine.
