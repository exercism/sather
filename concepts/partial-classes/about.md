# Partial Classes

```sather
partial class LABELLED is
   stub title : STR;                -- the including class must supply this
   stub year : INT;
   label : STR is return title + " (" + year + ")"; end;
end;

class FILM is
   include LABELLED;
   include AGED;                    -- another partial class
   title : STR is return "Gallipoli"; end;
   year : INT is return 1981; end;  -- meets both LABELLED's stub and AGED's
end;
```

A **partial class** is code written only to be included: what other languages call a mixin or a trait.
A `stub` is a routine's signature without a body, which every class that includes it must supply.

## The rules

| Written | Result |
| --- | --- |
| `#LABELLED` | refused: "Partial classes cannot be instantiated" |
| `x : LABELLED` | refused the same way: a partial class is not a type |
| `LABELLED::label` | refused: "No calls into partial classes allowed" |
| a stub left without a body | refused: "Unimplemented stub: FILM::year:INT" |
| `stub` in an ordinary class | refused: "Stub features or features without bodies not allowed" |

A stub is met by anything of that name in the including class: a routine written there, an `attr`, or a routine brought in by another `include`.
A partial class can include another partial class, and can declare attributes of its own, which every class that includes it gets.

## Why stub matters

A partial class is compiled with the rest of the program, and every call in it must name something.
Leave out a stub and `label` calls a `title` that `LABELLED` does not have: the compiler reports "No match for the internal call LABELLED::title:_".
The stub is also the documentation: the list of stubs at the top of a partial class is exactly what a class must provide to use it.

## With an abstract class

Partial classes and abstract classes answer different questions, as `include` and `<` always do in Sather:

```sather
abstract class $SHOW is
   label : STR;
end;

class FILM < $SHOW is
   include LABELLED;
   title : STR is return "Gallipoli"; end;
   year : INT is return 1981; end;
end;
```

`< $SHOW` says a `FILM` can be used wherever a `$SHOW` is wanted.
`include LABELLED` supplies the code for it.
A family of classes often shares one abstract class for the type and one or more partial classes for the code, with each class supplying only the stubs.

## In the library

The library is built this way.
`RO_BAG_INCL{ETP}` in `Library/Containers/bag_incl.sa` stubs `size`, `has`, `elt!` and a few more.
On top of them it supplies everything else a bag can answer.
Each bag class supplies the stubs and includes the rest.
Most of the library's partial classes end in `_INCL`, though nothing requires it.

`EXERCISM_TEST`, included by every test file in this track, is a partial class too.
