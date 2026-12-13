# Typecase

Usually you never have to ask what kind of object you have.
A `$CYCLE` variable might hold a unicycle or a road bike, and calling `wheels` just runs the right routine for whichever it is.

Sometimes you do have to ask.
`typecase` is how.

## $OB

`$OB` is the abstract class that **every** class belongs to.
A `$OB` variable can hold anything: a number, a string, or an object of a class you wrote.

```sather
   lost : $OB := "an umbrella";
   lost := 42;
   lost := #SEAT('C', 12);
```

The catch is that you can do almost nothing with it.
`$OB` has no routines, so `lost.size`, `lost + 1` and `lost.row` all fail to compile.
The value is in there, but the compiler does not know what it is.

## typecase

`typecase` checks what is really inside:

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

Each `when` line is called an **arm**.
Sather tries the arms from top to bottom and runs the first one that fits.

Inside an arm, the variable **is** that type.
In the `STR` arm, `lost` is a string, so `+` works on it.
In the `SEAT` arm, it is a seat, so `.number` works.
After the `typecase`, it is a plain `$OB` again.

Three things to watch for:

- `typecase` needs a variable, such as an argument or a local.
  `typecase a[0]` does not compile.
  Copy `a[0]` into a local first.
- An arm can name an abstract class, like `when $CYCLE then`.
  It catches every kind of cycle.
  Put it below any arm for one particular kind of cycle, or that arm will never be reached.
- If nothing fits and there is no `else`, the program stops with `No applicable type in typecase`.
  If anything else might turn up, write an `else`.

## is_eq takes any object

`=` calls a routine named `is_eq`.
In Immutable Classes, `is_eq` took `SAME`, another object of the same class.
That works for `=` between two of the same class.

The library wants more.
The abstract class `$IS_EQ` means "this class can be compared with `=`", and the routine it asks for is

```sather
   is_eq(e : $OB) : BOOL;
```

It takes a `$OB`, so it can be handed anything at all.
That is because the library compares things without knowing what they are.
A set might hold objects of several different classes, and it still has to check whether two of them are equal.

If the two things are different kinds, the answer is **false**.
`typecase` lets you say that:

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

Now `#SEAT('C', 12) = #SEAT('C', 12)` is true.
And `#SEAT('C', 12) = 12` is false, where before it would not even compile.

If you write `is_eq(other : SAME)` in a class marked `< $IS_EQ`, the compiler will refuse it.
`$IS_EQ` asks for an `is_eq` that takes a `$OB`, and one that only takes a seat is not the same thing.

## Other abstract classes need it too

`$IS_LT{T}` means "this class can be compared with `<`".
It starts like this:

```sather
abstract class $IS_LT{T} < $IS_EQ is
```

That `< $IS_EQ` means every `$IS_LT` is also an `$IS_EQ`.
So a class marked `< $IS_LT{SEAT}` has to write `is_lt(other : SEAT)` **and** `is_eq(other : $OB)`.
So if the compiler ever asks for an `is_eq` you did not expect, this is why.

`is_lt` is the easier of the two: it is only ever handed another seat, so it needs no `typecase`.

```sather
class SEAT < $IS_LT{SEAT} is

   readonly attr row : CHAR;
   readonly attr number : INT;

   ...

   is_lt(other : SEAT) : BOOL is
      if row /= other.row then return row < other.row; end;
      return number < other.number;
   end;

   is_eq(other : $OB) : BOOL is
      typecase other
      when SEAT then return row = other.row and number = other.number;
      else return false;
      end;
   end;

end; -- class SEAT
```

Now `#SEAT('B', 30) < #SEAT('C', 12)` is true: row B comes before row C, whatever the numbers.
In the same row, the lower number comes first.

The two routines have to agree: when neither seat is less than the other, they must be equal.
Here they do, because both look at the row and the number.

## When not to use it

If all the classes are yours, a `typecase` that checks for each one is usually a sign that a routine is missing from their abstract class.
Put the routine there, and Sather picks the right version by itself.
Then adding a new class does not mean finding and changing every `typecase`.

Use `typecase` when the type really is `$OB`.
That happens in `is_eq`, and whenever objects of unrelated classes, such as your own and the library's `STR`, end up in the same place.
