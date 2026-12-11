# Array Portions

```sather
class LOCKERS is
   include AREF{STR};          -- the array portion: one STR per locker
   attr building : STR;        -- ordinary attributes
   attr floor : INT;
end;

   bank ::= new(30);           -- inside LOCKERS: thirty elements, fixed
   bank.asize                  -- 30
   bank[2] := "Priya";
   bank[2]                     -- "Priya"
   bank.aelt!                  -- each element in order
```

## What it is

Including `AREF{T}` in a reference class gives each of its objects an **array portion**: elements of type `T` stored after the attributes, in the same object.
The size is chosen by `new(n)` when the object is made, and never changes.

Without it, the same data is an `attr` holding an `ARRAY{T}`: two objects, with the class pointing at the array.
That works, and is often what you want.
An array portion saves the second object and the step from one to the other.

## The routines

AREF's names all begin with `a`, so they rarely clash with the class that includes them.

| Routine | Does |
| --- | --- |
| `asize` | the number of elements |
| `aget(i)`, written `[i]` | element `i` |
| `aset(i, v)`, written `[i] := v` | set element `i` |
| `aelt!` | each element in order |
| `aelt!(start)` | each element from `start` on |
| `aind!` | each position, `0` to `asize - 1` |
| `aset!(v)` | set each element in turn, one per loop pass |
| `aclear` | set every element back to void or nought |
| `acopy(other)` | copy elements from another object of the same class, as many as fit |
| `create(n)` | a new object with `n` elements and every attribute void |

Inside the class, `[i]`, `asize` and `aelt!` need nothing in front of them: they act on the object itself.

## Where the size comes from

In a class with an array portion, `new` must be given the size.
`new` with no argument is an error there, and `new(n)` is an error in a class without one.
Positions run from `0` to `asize - 1`, and reading or writing outside them is no more checked in a normal build than it is for `ARRAY`.

A class whose objects are always the same size can say so with a constant:

```sather
   const asize : INT := 7;
```

`new` still takes the size, `new(7)`, but every reader of the class knows it, and so does the compiler.

## Choosing the names

`include AREF{T}` brings everything in under AREF's names.
Renaming and leaving out work as for any include:

```sather
   include AREF{STR} aget -> locker, aset -> private aset;
```

Outside the class, element `i` is then `bank.locker(i)`.
Making `aset` private stops code outside the class changing elements one at a time, while `[i] := v` still works inside it.
Leaving `aset` out altogether, with `aset -> ;`, would break `[i] := v` inside the class too, since that is a call to `aset`.
`private include AREF{T}` keeps all of AREF's routines inside the class, so the class decides what to offer.

## The library is built this way

`ARRAY{T}` is a class that privately includes `AREF{T}` and adds `size`, searching, sorting and the rest on top.
`FMAP`, `FSET` and `FLIST` include it too, for their storage.
When a library container is full, it makes a new, larger object and copies across, because an array portion cannot grow.

## Immutable classes

An immutable class gets an array portion by including `AVAL{T}` instead.
Its size is fixed in the class by `asize`, since immutable objects are not made with `new`.
