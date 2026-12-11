# Hash Functions

```sather
class LOCKER < $HASH is
   readonly attr block : CHAR;
   readonly attr number : INT;

   is_eq(other : $OB) : BOOL is
      typecase other
      when LOCKER then return block = other.block and number = other.number;
      else return false;
      end;
   end;

   hash : INT is return block.int * 100 + number; end;
end;

   owners ::= #FMAP{LOCKER,STR};     -- a LOCKER can now be a key
   broken ::= #FSET{LOCKER};         -- or an element of a set
```

## The promise

```sather
abstract class $HASH < $IS_EQ is
   hash : INT;
end;
```

`$HASH` includes `$IS_EQ`, so a class under it writes `hash : INT` and `is_eq(other : $OB)`.
`FMAP`, `FSET` and the other hashed containers look for that promise when they are handed a key.

## The rule

Equal objects must have equal hashes: if `a = b` then `a.hash = b.hash`.
Build the hash from the attributes `is_eq` compares, and from nothing else.

Different objects may share a hash.
That is a **collision**, and it costs time, not correctness: the container checks with `is_eq` before believing two keys are the same.
A hash that answers `0` for everything obeys the rule and works, slowly.

## What a container does with a key

| The key's class | A map or set treats two keys as the same when |
| --- | --- |
| promises `$HASH` | their hashes match and `is_eq` says so |
| promises neither `$HASH` nor `$IS_EQ` | they are the very same object |
| promises `$IS_EQ` but not `$HASH` | it cannot say, and raises an exception |

The second row holds even for a class that has written `is_eq` and `hash`, if it has not written `< $HASH`.
The routines are there, but nothing told the library to use them.

The third row's exception reads `Cannot provide a default hash for:LOCKER since is_eq is defined.`
Once a class has its own idea of equal, the library has no hash that is sure to agree with it, and it refuses to guess.

## A set may not hash at first

An `FMAP` asks for the hash from the first key put in.
An `FSET` holding five elements or fewer keeps them in a row and compares each with `is_eq`, without calling `hash` at all.
It starts hashing when the sixth goes in.

So a set can seem to work with a wrong hash, or with `$IS_EQ` and no `$HASH`, until it grows.
Test a class that is to be an element with more than a handful of them.

## Building a hash

The library's own types are under `$HASH` already, so their hashes can be used as parts:

```sather
   12.hash
   'C'.hash
   "Priya".hash
```

Those hashes are large numbers, and ordinary `*` and `+` on them can overflow, which stops a program built with checking on.
`mtimes` and `mplus` are multiplication and addition that wrap round instead, which does a hash no harm.
To combine parts, multiply the hash so far by a number and add the next part:

```sather
   hash : INT is
      return title.hash.mtimes(31).mplus(author.hash).mtimes(31).mplus(year);
   end;
```

Adding alone lets swapped parts collide, and so does multiplying the parts together.
When the parts are small numbers, as a locker's block and number are, plain `*` and `+` are enough.

## Keys that change

A container reads a key's hash when the key goes in.
If an attribute the hash depends on changes afterwards, the key is in the place its old hash chose, and can no longer be found.

Make those attributes `readonly`, or use an `immutable class`, which cannot change at all.
An immutable class has no default to fall back on: used as a key without promising `$HASH`, it stops the program.
