# Shared Attributes

An `attr` is kept in each object: every scoreboard has a score of its own.
Some things belong to no one object.

A stadium has a turnstile at each gate.
Each turnstile counts the people who came through it, and the stadium also wants to know how many are inside altogether.
That total is not any one turnstile's to keep.

## One for the whole class

`shared` declares a value that is kept once, for the class, however many objects there are:

```sather
class TURNSTILE is

   attr clicks : INT;        -- one in each turnstile
   shared crowd : INT;       -- one for all of them

   create : SAME is
      return new;
   end;

   click is
      clicks := clicks + 1;
      crowd := crowd + 1;
   end;

end; -- class TURNSTILE
```

Inside the class a shared attribute is used by name, exactly as an `attr` is.
The difference is in what happens next:

```sather
   north ::= #TURNSTILE;
   south ::= #TURNSTILE;
   north.click;
   north.click;
   south.click;

   north.clicks           -- 2
   south.clicks           -- 1
   north.crowd            -- 3
   south.crowd            -- 3: the same one
```

Both turnstiles added to the one `crowd`, and both see what the other did to it.

## No object needed

A shared attribute is there before any object has been made.
From outside the class, write the class name in front:

```sather
   TURNSTILE::crowd              -- read it
   TURNSTILE::crowd := 0;        -- change it
```

A routine that uses only shared attributes needs no object either, and is called the same way:

```sather
   is_full : BOOL is
      return crowd >= 5000;
   end;
```

```sather
   TURNSTILE::is_full            -- false
```

Routines were called like this in every exercise before Scoreboard.
None of those classes had anything to remember.
This one does.

## It starts empty

A shared attribute nobody has set holds zero for an `INT`, `false` for a `BOOL`, and void for a string or object, as an `attr` does.
It can be given a starting value where it is declared:

```sather
   shared capacity : INT := 5000;
```

## It is not a constant

A `const` also belongs to the class, and can never change.
A `shared` can be changed by any routine of the class, at any time.

Use `const` for a value fixed when the program is written, and `shared` for one the program works out as it runs.

## It outlives every object

Making a new turnstile does not set `crowd` back to zero, and nor does anything else.
A shared attribute keeps its value until a routine changes it, for as long as the program runs.

So a class with shared attributes usually has a routine that puts them back to how they started:

```sather
   empty_stadium is
      crowd := 0;
   end;
```

```sather
   TURNSTILE::empty_stadium;
   TURNSTILE::crowd              -- 0
   north.clicks                  -- still 2
```

`north` keeps its own `clicks`.
Only the shared attribute went back.
