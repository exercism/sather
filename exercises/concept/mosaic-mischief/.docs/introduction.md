# Hash Functions

A map with ten thousand keys does not look through all ten thousand to find one.
It asks the key for a number, its **hash**, and uses that number to go almost straight to the right place.

A cloakroom works the same way.
The ticket number says which peg the coat is on, so nobody searches every peg.

`STR`, `INT` and `CHAR` already know how to answer with a hash, which is why they have worked as keys all along.
A class you write does not, until you say how.

## What goes wrong without one

Say a school `LOCKER` is known by its block, which is a letter, and its number.
Suppose it is used as the key of a map of who has which locker, with nothing more written:

```sather
   owners ::= #FMAP{LOCKER,STR};
   owners := owners.insert(#LOCKER('C', 12), "Priya");
   owners.has_ind(#LOCKER('C', 12))        -- false
```

The second `#LOCKER('C', 12)` is a different object from the first.
With nothing to tell it otherwise, the map treats two objects as the same key only when they are the very same object.

## Promising $HASH

The library's name for "this can be a key" is `$HASH`.
It asks for one routine, and it includes `$IS_EQ`, just as `$IS_LT` does:

```sather
abstract class $HASH < $IS_EQ is
   hash : INT;
end;
```

So a class marked `< $HASH` writes two routines: `hash`, and the `is_eq(other : $OB)` from Typecase.

```sather
class LOCKER < $HASH is

   readonly attr block : CHAR;
   readonly attr number : INT;

   ...

   is_eq(other : $OB) : BOOL is
      typecase other
      when LOCKER then return block = other.block and number = other.number;
      else return false;
      end;
   end;

   hash : INT is
      return block.int * 100 + number;
   end;

end; -- class LOCKER
```

Now the owner is found, because the map asks each locker for its hash and then checks with `is_eq`.
The same goes for a set: `FSET{LOCKER}` holds one of each locker, however many times an equal one is put in.

Both halves are needed, and so is the `< $HASH`.
A class that writes `hash` and `is_eq` but does not promise `$HASH` is treated as though it had written neither.

## The one rule

**Two objects that are equal must have the same hash.**

The map uses the hash to decide where to look.
If two equal lockers answered with different hashes, the map would look in the wrong place and say the locker was not there.

The way to keep the rule is to build the hash from exactly the attributes that `is_eq` compares, and nothing else.

## A hash that spreads

The rule does not run the other way: two different objects may share a hash.
The map copes, by checking with `is_eq`, but every shared hash is more searching, so a good hash shares as few as it can.

Adding the parts together is a poor hash:

```sather
   hash : INT is return block.int + number; end;     -- poor
```

Locker B2 and locker A3 get the same answer, because a block one further on makes up for a number one smaller.
Multiplying one part by something larger than the other part can reach keeps them apart, which is what the `* 100` does for a school with fewer than a hundred lockers in a block.
