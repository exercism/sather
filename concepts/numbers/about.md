# Numbers

`INT` holds a whole number.
In this Sather it is exactly 32 bits, so it counts from -2147483648 to 2147483647.
Those two ends are `INT::minval` and `INT::maxval`.

Going past either end is checked when the program is compiled with `-chk`, as the tests are: the program stops with "Integer overflow on plus" (or `minus`, `times`).
Compiled without `-chk`, it wraps round silently instead, so `INT::maxval + 1` is `INT::minval` and nothing says so.

```sather
   patients : INT is
      return 42;
   end;
```

## Arguments

A routine takes arguments in brackets, each with a type:

```sather
   dose(kilos : INT, per_kilo : INT) : INT is
      return kilos * per_kilo;
   end;
```

Arguments that share a type can share the declaration, which is the usual style:

```sather
   dose(kilos, per_kilo : INT) : INT is
```

## Arithmetic

| Operator | Meaning |
| --- | --- |
| `+` | add |
| `-` | subtract, and negate |
| `*` | multiply |
| `/` | divide, discarding the remainder |
| `%` | the remainder of that division |

`/` between two `INT`s never produces a fraction:

```sather
7 / 2      -- 3
7 % 2      -- 1
```

If you want a fraction you need `FLTD`, which comes later.

Multiplication and division bind more tightly than addition and subtraction, as in ordinary arithmetic.
Brackets group when you need something else:

```sather
2 + 3 * 4        -- 14
(2 + 3) * 4      -- 20
```

## Variables

```sather
   daily ::= kilos * per_kilo;     -- make one; the type comes from the value
   daily := daily + 1;             -- give it a new value
```

~~~~exercism/caution
**If the compiler says** `No match for the internal call VET::daily(INT)`

The first time you use a variable, it needs `::=`, with two colons.
Without them, Sather doesn't know `daily` is a new variable, so it looks for a routine called `daily` and can't find one.
(`VET` is the name of your class.)
~~~~

The type can also be written out, with or without a starting value:

```sather
   tablets : INT := 20;
   left : INT;                     -- starts at 0
   morning, evening : INT;         -- two at once
```

A variable given no value starts as `0` for an `INT`, `false` for a `BOOL`, and void for a `STR`.
`::=` always needs a value with a type, so `x ::= void;` is rejected; write `x : STR;` instead.

A variable lasts until the end of the routine that made it.
Its type never changes: `tablets := "none";` does not compile.

Sather's own words cannot be used as names.
That includes `result`, which is an ordinary name in many other languages.
In Sather it means the routine's answer, and postconditions use it.

## Useful routines on INT

```sather
7.max(3)     -- 7
7.min(3)     -- 3
(-7).abs     -- 7
7.str        -- "7", the number written as text
```

`.str` is how a number becomes part of a sentence, once you have met strings.
