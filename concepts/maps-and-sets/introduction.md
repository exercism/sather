# Maps and Sets

An array holds values in numbered positions.
Sometimes the useful label is not a number.

## Maps

A **map** pairs each **key** with a **target**.
Look something up by its key and the map gives you what was filed under it.

`FMAP{K,T}` is a map from keys of type `K` to targets of type `T`.
A hardware store's stock list, pairing a tool's name with how many are on the shelf, is `FMAP{STR,INT}`.

```sather
   stock ::= #FMAP{STR,INT};
   stock := stock.insert("hammer", 12);
   stock.get("hammer")            -- 12
```

## Always assign the answer back

Look again at that middle line.
`insert` answers the map with the extra pair in it, and the answer has to be kept:

```sather
   stock := stock.insert("hammer", 12);     -- yes
   stock.insert("hammer", 12);              -- no: the answer is lost
```

This is the same rule as `FSTR`, and for the same reason.
The answer is usually the very map that went in, changed in place; occasionally, when the map has run out of room, it is a larger one.
Since you cannot tell which, **use the answer and stop using the old name.**
A name left over from before an `insert` may be out of date or may not describe a usable map at all.

That also means a map handed to a routine is not safe from it.
If the original has to survive, take a `copy` and change that instead:

```sather
   spare ::= stock.copy;
   spare := spare.insert("ladder", 3);
   stock.has_ind("ladder")        -- false: stock is as it was
```

## Is it there?

`has_ind` asks whether a key is in the map.
The name is short for "has index", an index being what these maps call a key.

```sather
   stock.has_ind("hammer")        -- true
   stock.has_ind("ladder")        -- false
```

Asking for a key that is not there does **not** complain.
`get` hands back the empty value for the type — zero for an `INT`, and void for a `STR`, which will go wrong later and somewhere else.
Zero is no better: the store would seem to have run out of ladders, when it has never sold them at all.
So look before you fetch:

```sather
   if stock.has_ind(tool) then
      #OUT + stock.get(tool) + " on the shelf\n";
   end;
```

## Sets

A **set** holds values with no repeats and no order.
`FSET{T}` is a set of values of type `T`.

```sather
   aisles ::= #FSET{STR};
   aisles := aisles.insert("paint");
   aisles := aisles.insert("paint");   -- already there; nothing changes
   aisles.size                         -- 1
   aisles.has("paint")                 -- true
```

Inserting something twice leaves one copy.
That is what a set is for: collecting things while forgetting how often each turned up.

`has` asks whether a value is in the set.
It is the set's counterpart to a map's `has_ind`.

`insert` on a set answers the set to use from then on, exactly as it does for a map, so assign it back every time.

## Taking things out

`delete` is the opposite of `insert`.
On a map it takes a key and removes that key and its target; on a set it takes the value to remove.

```sather
   stock := stock.delete("hammer");
   stock.has_ind("hammer")             -- false

   aisles := aisles.delete("paint");
   aisles.has("paint")                 -- false
```

Deleting something that is not there changes nothing and does not complain.
Like `insert`, `delete` answers the container to use from then on, so assign it back.

## How many

`.size` works on both: how many pairs a map holds, and how many values are in a set.

## Walking one

Each kind has iterators for visiting everything it holds:

| Iterator | Gives |
| --- | --- |
| `m.ind!` | each key of a map |
| `m.target!` | each target of a map |
| `s.elt!` | each value of a set |

```sather
   total ::= 0;
   loop
      total := total + stock.target!;    -- every tool on every shelf
   end;
```

Neither a map nor a set has an order, so never depend on which comes first.
Don't insert into or delete from a map or set while walking it.
