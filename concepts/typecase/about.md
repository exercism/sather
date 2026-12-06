# Typecase

```sather
   typecase thing
   when STR then ...           -- in here, thing is a STR
   when $CYCLE then ...        -- any kind of $CYCLE
   else ...                    -- anything else
   end;
```

## The rules

- The arms are tried from top to bottom. Only the first one that fits runs.
- Inside an arm, the variable has that arm's type. You cannot assign a new
  value to it there.
- `typecase` needs a variable (a local or an argument), not an expression.
- If no arm fits and there is no `else`, the program stops with
  `No applicable type in typecase`.
- A void variable fits no arm, so it goes to the `else`.

## $OB

Every class belongs to `$OB`, including `INT`, `STR` and your own
immutable classes. A `$OB` that has never been given a value is void.

## The library's way of writing is_eq

`$IS_EQ` asks for `is_eq(e : $OB) : BOOL`. `$IS_LT{T}` includes `$IS_EQ`,
so it asks for it too.

The library's own classes write two `is_eq` routines. Sather picks one by
the type of the argument:

```sather
   is_eq(other : SAME) : BOOL is
      -- the real comparison, when other is the same class
      return row = other.row and number = other.number;
   end;

   is_eq(other : $OB) : BOOL is
      -- anything else: only equal if it is the same class
      typecase other
      when SAME then return is_eq(other);
      else return false;
      end;
   end;
```

`SAME` means "the class this is written in". So the second routine can be
copied, word for word, into any class. Inside the `when SAME` arm, `other`
is a `SAME`, so `is_eq(other)` calls the first routine, not itself.

Writing only the `$OB` version, with the comparison in its arm, works just
as well.

## What makes a good is_eq

- It answers false for anything of a different class, and false for void.
- It gives the same answer both ways round: if `a = b`, then `b = a`.
- Its answer for an object does not change later. A key whose `is_eq`
  answer changes after it goes into a map may never be found again.
- If the class also has `is_lt`, the two agree: when neither `a < b` nor
  `b < a`, then `a = b`.

## typecase or a routine in the abstract class?

If every class should have a routine, put it in their abstract class.
Sather then picks the right version for each object, and a new class needs
no changes anywhere else.

Use `typecase` when you cannot do that: the argument is `$OB` because the
library says so, or the objects come from classes you cannot add a routine
to, such as `STR` and `INT`.
