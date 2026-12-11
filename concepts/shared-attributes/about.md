# Shared Attributes

```sather
   shared crowd : INT;
   shared capacity : INT := 5000;
```

A `shared` attribute is kept once for the class.
Every object of the class, and every routine called on the class itself, reads and changes the same one.

| Declared | Kept | Can change |
| --- | --- | --- |
| `attr` | once in each object | yes |
| `shared` | once for the class | yes |
| `const` | once for the class | no |

## Using one

Inside the class it is used by name.
Outside, either the class or any object of it will do:

```sather
   TURNSTILE::crowd          -- needs no object
   north.crowd               -- the same value
```

Prefer the class name.
`north.crowd` reads as though the crowd were `north`'s own.

A shared attribute exists before the first object is made, and after the last one is gone.
Without a starting value it holds zero, `false` or void, like an `attr`.

## private and readonly

A plain `shared` can be changed by anybody:

```sather
   TURNSTILE::crowd := -40;      -- compiles
```

The same two words that guard an `attr` guard a `shared`:

```sather
   readonly shared crowd : INT;       -- anybody may read it; only the class changes it
   private shared tally : INT;        -- only the class may read it or change it
```

`readonly` or `private` is the one to reach for.
The point of keeping a count in the class is that the class is the only thing that knows how to keep it right.

## Shared objects

A shared attribute can hold an object, such as an array:

```sather
   private shared gates : ARRAY{STR} := |"north", "south"|;
```

There is one array, and every object of the class sees a change made to it.

## Routines that need no object

A routine that touches only shared attributes and constants can be called on the class:

```sather
   TURNSTILE::empty_stadium;
```

A routine that reads an `attr` cannot: there is no object for the attribute to come from, and the program stops.

## What it costs

A routine that reads a shared attribute no longer depends only on its arguments.
The answer depends on everything that has happened to the class so far.

- Two calls with the same arguments can give different answers.
- The order things are called in starts to matter.
- A test has to put the class back to a known state first, which is what a reset routine is for.

So keep shared state small, keep it `private` or `readonly`, and give the class one routine that resets all of it.
When a value could just as well be an argument, or an `attr` of one object that is passed around, prefer that.

A shared attribute earns its place when the thing really is one per class: a count of objects made, the next number to hand out, a setting every object must agree on.
