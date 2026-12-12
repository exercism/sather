# Partial Classes

`troupe-routines` included a complete class: one that could also be used on its own.
Some code is only ever meant to be included.
It is written to be mixed into other classes, and it leans on routines that each of those classes supplies.
Sather writes that as a **partial class**.

```sather
partial class LABELLED is

   stub title : STR;

   stub year : INT;

   label : STR is return title + " (" + year + ")"; end;

end; -- partial class LABELLED

class FILM is

   include LABELLED;

   title : STR is return "Gallipoli"; end;

   year : INT is return 1981; end;

end; -- class FILM
```

`FILM::label` is `"Gallipoli (1981)"`.

## stub

A `stub` line is a routine's signature with no body.
It says: whoever includes this class must supply a routine of this name.
`label` can call `title` and `year` because the stubs declare them.
Without the stubs, the compiler would not know what `title` is when it reads `LABELLED`.

A class that includes `LABELLED` and leaves a stub without a body does not compile:

```
Unimplemented stub: FILM::year:INT
```

The stub can be met by a routine, as here, or by an `attr` of the same name and type.
Only a partial class may have stubs.

## Only for including

A partial class is not a class of objects.
`#LABELLED` is refused ("Partial classes cannot be instantiated"), and so is a call such as `LABELLED::label`: there is no `title` for it to use until some class supplies one.
The only thing to do with a partial class is `include` it.
Renaming and leaving out work just as for any include.

## Mixing several

A class can include as many partial classes as it likes, each adding one piece:

```sather
partial class AGED is

   stub year : INT;

   age_in(now : INT) : INT is return now - year; end;

end; -- partial class AGED

class FILM is

   include LABELLED;
   include AGED;

   title : STR is return "Gallipoli"; end;

   year : INT is return 1981; end;

end; -- class FILM
```

Both partial classes stub `year`, and the one `year` that `FILM` writes meets both.

A stub can also be met by a real routine that another included class brings in.
If one partial class has `stub label : STR;` and is included alongside `LABELLED`, the `label` from `LABELLED` is the one it gets.
The including class need not write it at all.

## You have been using one

Every test file in this track starts with `include EXERCISM_TEST;`.
`EXERCISM_TEST` is a partial class: it supplies `class_name`, `test` and `finish` to whichever test class includes it.
