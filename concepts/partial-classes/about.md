# Partial Classes

```sather
partial class PIE is
   stub filling : STR;                              -- the including class writes this
   label : STR is return filling + " pie"; end;     -- and gets this
end;

class APPLE_PIE is
   include PIE;
   filling : STR is return "Apple"; end;
end;
```

## What a partial class is

A `partial class` exists only to be included.
It cannot be made with `new` or `#`, its routines cannot be called on it directly, and it is not a type: no variable can be a `PIE`, and an `APPLE_PIE` cannot be passed where a `PIE` is asked for.

In return it may contain **stubs**.
A `stub` is a signature with no body, and every class that includes the partial class has to supply a routine that matches it.
The partial class's own routines may call its stubs.

Everything else is as in any class: attributes, `create`, `private`, constants, and includes of its own.

## What the compiler says

| Mistake | Message |
| --- | --- |
| a stub left unwritten | `Unimplemented stub: APPLE_PIE::filling:STR` |
| `#PIE` or a variable of type `PIE` | `Partial classes cannot be instantiated.` |
| `PIE::label` | `No calls into partial classes allowed.` |

All three are found when the program is compiled, before anything runs.

## Partial classes and abstract classes

They look alike, since both list routines without bodies, and they do opposite jobs.

| | Abstract class `$BAKED` | Partial class `PIE` |
| --- | --- | --- |
| Is a type | yes | no |
| Holds code | no | yes |
| Joined with | `<` | `include` |
| Bodiless routines mean | "a subtype must have this" | "an including class must write this" |

A class often uses one of each: `class APPLE_PIE < $BAKED is include PIE; ... end`.
The abstract class says what the class can be used as, and the partial class supplies most of how.

Languages that join code reuse and subtyping in one `extends` have a single thing, the abstract base class, doing both jobs.
Sather's partial class is closer to what other languages call a mixin or a trait.

## Attributes in a partial class

An attribute in a partial class is copied like anything else, so each including class gets its own.
A `create` in the partial class can use `new` and `SAME`, and they mean the including class:

```sather
partial class PIE is

   readonly attr baked_on : STR;

   create(day : STR) : SAME is
      pie ::= new;
      pie.baked_on := day;
      return pie;
   end;

   ...

end; -- partial class PIE
```

`#APPLE_PIE("Monday")` then makes an `APPLE_PIE`.

## Renaming still works

Everything from Code Inclusion applies.
An including class can rename a routine, or leave one out with `-> ;` and write its own.
A stub can be filled by an attribute as well as by a routine, since an attribute is read through a routine of the same name.

## One partial class, several includes

A class may include several partial classes, each bringing one ability and asking for what it needs.
The test files on this track do it: each includes a partial class named `EXERCISM_TEST`, which supplies `class_name`, `test` and `finish`.
