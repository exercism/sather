# Array Portions

A bank of school lockers is in a building, on a floor, and has a name on each locker.
The number of lockers is settled when the bank is built, and never changes.

A class could keep the building and the floor in two attributes, and the names in a third attribute holding an `ARRAY{STR}`.
That makes two objects: the bank, and the array it points to.
With an array portion, the names are stored in the bank itself, after its attributes.

## Including AREF

```sather
class LOCKERS is

   include AREF{STR};

   attr building : STR;
   attr floor : INT;

end; -- class LOCKERS
```

`include AREF{STR}` gives every `LOCKERS` object an **array portion**: a row of `STR` values that comes after its attributes, in the same object.

## Making one with new(n)

In a class with an array portion, `new` takes one argument: how many elements the array portion has.

```sather
   build(where : STR, level, count : INT) : SAME is
      bank ::= new(count);
      bank.building := where;
      bank.floor := level;
      return bank;
   end;
```

`new(count)` makes the object, attributes and array portion together.
After that the size is fixed: there is no growing or shrinking an array portion.
Each element starts as void, or nought for numbers, just as in a new `ARRAY`.

## Using the array portion

AREF's routines all start with `a`, so that they don't clash with the class's own names.

```sather
   bank.asize                 -- how many elements
   bank[2] := "Priya";        -- set one
   bank[2]                    -- read one
   loop #OUT + bank.aelt! + "\n"; end;   -- each element, in order
```

Inside the class, the object's own elements are `[i]`, with nothing in front of the brackets, and `aelt!` and `asize` need nothing in front either.

```sather
   empty_count : INT is
      n ::= 0;
      loop if void(aelt!) then n := n + 1; end; end;
      return n;
   end;
```

As with `ARRAY`, positions run from `0` to `asize - 1`.

AREF also has a `create(n : INT)` of its own, so `LOCKERS::create(30)` makes a bank of thirty lockers with no building, on floor nought.
A `create` of the class's own that takes different arguments sits alongside it without any renaming.
