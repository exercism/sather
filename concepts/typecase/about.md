# Typecase

```sather
   typecase thing
   when STR then ...           -- thing is a STR in here
   when $CYCLE then ...        -- anything conforming to $CYCLE
   else ...
   end;
```

## The rules

- The arms are tried in order; the first whose type the object conforms to
  runs, and no other.
- Inside an arm the variable has the arm's type. Assigning to it there is
  not allowed, since that could break the promise.
- `typecase` takes a local variable or an argument, not an expression.
- With no `else` and no matching arm, the program stops at run time with
  `No applicable type in typecase`.
- A void variable matches no arm.

## $OB

Every class conforms to `$OB`, including `INT`, `STR` and immutable classes
of your own. A `$OB` that has never been assigned is void.

## Equality, the library's way

`$IS_EQ` requires `is_eq(e : $OB) : BOOL`, and is included in `$IS_LT{T}`
and `$HASH`. The library's own classes write two routines and let
overloading choose between them:

```sather
   is_eq(other : SAME) : BOOL is
      -- the real comparison, for when both sides are known to be the same
      return row = other.row and number = other.number;
   end;

   is_eq(other : $OB) : BOOL is
      -- for everything else: equal only if it is the same kind of thing
      typecase other
      when SAME then return is_eq(other);
      else return false;
      end;
   end;
```

`when SAME` names the class being written, so the second routine is the
same text in every class that uses it. Inside that arm `other` is a `SAME`,
so `is_eq(other)` calls the first routine rather than itself.

One `is_eq($OB)` with the comparison in its arm, as in the introduction, is
equally correct.

## What a good is_eq is

- It answers false for anything of a different class, and false for void.
- It agrees with itself both ways round: if `a = b` then `b = a`.
- It is about what the object holds, and does not change over the object's
  life while it sits in a set or table. An object whose `is_eq` answer
  changes after it has been put in a hash table may never be found again.
- If the class also has `is_lt`, the two agree: when neither `a < b` nor
  `b < a`, then `a = b`.

## typecase or dispatch

A routine every class of yours should have goes in their abstract class,
and dispatch picks the right one: no `typecase`, and a new class needs no
edits elsewhere. `typecase` is for when you cannot do that: the argument is
`$OB` because the library said so, or the values come from classes you
cannot add a routine to, such as `STR` and `INT`.
