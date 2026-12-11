# Hints

## General

- The tests make a new `TILE` every time they ask about a position.
  Tasks 3 and 4 can only work once a new tile counts as the same key as an equal one laid or stolen earlier, which is what tasks 1 and 2 arrange.

## 1. Say when two tiles are equal

- The argument is a `$OB`, so it might be anything.
  `typecase` finds out whether it is a tile.
- Inside the arm for a tile, compare both attributes.
- Everything else goes to the `else`.

## 2. Give a tile a hash

- The promise goes on the first line of the class, after its name.
- Use both the row and the column, and nothing else.
- Adding them gives positions like (1, 2) and (2, 1) the same hash.
  Multiply one of them first, by a number the other can never reach.

## 3. Lay the tiles

- `colours` is already declared, and starts as an empty map.
- Putting a pair into a map answers the map, which has to be kept.
- Look before you fetch: a key that is not there has no colour to give.

## 4. Keep track of the magpie

- `stolen` is already declared, and starts as an empty set.
- A set keeps one of each element, however often an equal one goes in, so there is no need to check first.
- If the count goes wrong only after several tiles are stolen, look again at `hash` and at the promise on the class.
