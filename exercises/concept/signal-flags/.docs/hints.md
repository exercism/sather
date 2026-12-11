# Hints

## General

- The array portion comes from one `include` line inside the class.
  The element type goes in the braces.
- Until that line is there, the tests cannot compile, because they ask for `asize` and `[i]`.

## 1. Make up a hoist

- In a class with an array portion, `new` takes the number of elements.
- `create` is a routine of the class, not of a hoist, so set the ship's name on the object `new` gave you, then return it.

## 2. Spell a word

- Don't size the hoist by hand: `create` already makes a hoist of any size, so call it with the word's length.
- A string can be indexed like an array, and `ind!` yields each of its positions.
- Setting a flag is `[i] := ...` on the hoist you made.

## 3. Read the message

- `aelt!` yields each flag in order, and inside the class it needs nothing in front of it.
- Building a string a character at a time is a job for `FSTR`, and `asize` tells you how big it will be.
