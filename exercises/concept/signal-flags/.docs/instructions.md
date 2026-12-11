# Instructions

A ship can spell a message by hoisting a row of signal flags up its mast, one flag for each letter.
Once a hoist is made up, it has the flags it has: a longer message needs a new hoist.

`HOIST` keeps the ship's name in an attribute.
Give it an array portion of `CHAR`, one element per flag, and write its three routines.

## 1. Make up a hoist

Add the array portion to `HOIST`, then write `create`, which takes the ship's name and how many flags the hoist has room for.

```sather
h ::= HOIST::create("Kestrel", 4);
h.ship
-- => "Kestrel"
h.asize
-- => 4
```

## 2. Spell a word

`spell` takes the ship's name and a word, and makes a hoist with exactly one flag for each letter of the word, in order.

```sather
h ::= HOIST::spell("Kestrel", "SOS");
h.asize
-- => 3
h[1]
-- => 'O'
```

## 3. Read the message

`message` reads the flags from first to last and answers them as a string.

```sather
HOIST::spell("Tui", "AHOY").message
-- => "AHOY"
```
