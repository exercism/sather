# Hints

## General

- The stub declares the two attributes each badge keeps.
  What the whole class keeps is for you to declare, with `shared`, next to them.
- Inside the class a shared attribute is used by name, as an `attr` is.

## 1. Open the badge desk

- Declare a shared `INT` for the count.
- `reset` answers nothing, so it has no `:` and no type: just the name, then `is`.
  It sets the count to zero.
- `issued` returns the count.
- Task 3 gives `reset` a second thing to set.

## 2. Hand out a badge

- `create` starts by making the object with `new`.
- Add one to the shared count first, then give the new badge that number.
- The count belongs to the class, so it has no object in front.
  The name and the number belong to the new badge, so they do.

## 3. Reveal the camp

- A second shared attribute, this time a `STR`.
- A shared `STR` starts void, not as the name the instructions ask for, so `reset` has to set it.
- `label` joins five pieces with `+`.
  `+` will join a number onto a string, so the number needs no converting.

## 4. The newest badge

- The newest badge is the one whose number is the same as the count.
- Compare the two and return the answer; no `if` is needed.
