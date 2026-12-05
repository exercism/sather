# Typecase

Most of the time Sather decides which routine runs by itself. A `$CYCLE`
variable holding a unicycle runs `UNICYCLE::wheels`, and the code calling
`wheels` never asks what it holds.

Sometimes the asking cannot be avoided. Then the question is `typecase`.

## $OB

`$OB` is the abstract class every class conforms to. A `$OB` variable can
hold a number, a string, an array, or an object of a class of your own:

```sather
   lost : $OB := "an umbrella";
   lost := 42;
   lost := #SEAT('C', 12);
```

What it cannot do is much with any of them. `$OB` promises no routines, so
`lost.size`, `lost + 1` and `lost.row` are all compile errors. The value is
there, but the compiler does not know what it is.

## typecase

`typecase` finds out:

```sather
   describe(lost : $OB) : STR is
      typecase lost
      when STR then return "labelled \"" + lost + "\"";
      when INT then return "ticket number " + lost;
      when SEAT then return "left on seat " + lost.number;
      else return "unidentified";
      end;
   end;
```

The arms are tried in order, and the first whose type the object conforms
to runs. Inside that arm the variable **has that type**: `lost` is a `STR`
in the first arm, so `+` works on it, and a `SEAT` in the third, so
`.number` does. Outside the arms it is a `$OB` again.

A few rules:

- `typecase` takes a variable: an argument or a local. `typecase a[0]` does
  not compile; copy it into a local first.
- An arm may name an abstract class, as in `when $CYCLE then`, and catches
  everything that conforms to it. Put the narrower arms first, or the
  broad one takes them.
- With no `else`, an object that matches no arm stops the program with
  `No applicable type in typecase`. If something other than the named types
  can arrive, write the `else`.

## is_eq takes any object

`=` calls `is_eq`. Immutable Classes wrote `is_eq` taking `SAME`, which is
enough for `=` between two of the same class.

The library asks for more. The abstract class `$IS_EQ` is a promise that
`=` makes sense, and its routine is

```sather
   is_eq(e : $OB) : BOOL;
```

The argument is `$OB` because the library compares things it knows nothing
about: a set holding objects of several classes still has to ask whether
two of them are equal. The answer for two different kinds of thing is
simply **false**, and `typecase` is how to give it:

```sather
class SEAT < $IS_EQ is

   readonly attr row : CHAR;
   readonly attr number : INT;

   ...

   is_eq(other : $OB) : BOOL is
      typecase other
      when SEAT then return row = other.row and number = other.number;
      else return false;
      end;
   end;

end; -- class SEAT
```

Now `#SEAT('C', 12) = #SEAT('C', 12)` is true, and `#SEAT('C', 12) = 12` is
false rather than a compile error.

Writing `is_eq(other : SAME)` with `< $IS_EQ` is a compile error: the
signature `$IS_EQ` asks for is `is_eq($OB)`, and one taking a seat does not
give it.

## Other promises include it

`$IS_EQ` is part of other abstract classes. `$IS_LT{T}`, the promise that
`<` works, is declared

```sather
abstract class $IS_LT{T} < $IS_EQ is
```

so a class promising `$IS_LT{SEAT}` writes `is_lt(other : SEAT)` **and**
`is_eq(other : $OB)`.

`$HASH` includes `$IS_EQ` too. Any object can be a key in a hash table such
as `FMAP`, but the table can only be relied on to find a key that is equal
to one stored, rather than the very same object, when the key's class
promises `$HASH`.

When the compiler asks for an `is_eq` you did not expect, this is why.

## When not to

If every class involved is yours and a routine belongs to them all, a
`typecase` over them is usually a routine that belongs in their abstract
class. Adding a fourth class then means editing every `typecase`, where
dispatch would have needed nothing.

`typecase` earns its place when the type really is `$OB`: in `is_eq`, and
wherever values of unrelated classes, including the library's own, end up
together.
