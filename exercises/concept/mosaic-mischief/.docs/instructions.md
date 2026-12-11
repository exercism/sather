# Instructions

The school is laying a mosaic in the courtyard: four rows of four coloured tiles.
A magpie has taken a liking to it, and tiles keep going missing.

A `TILE` is a position in the mosaic, a row and a column, each from 0 to 3.
`MOSAIC` keeps the colour laid at each position in a map, and the positions the magpie has robbed in a set.
Both use a `TILE` as the key, so first a `TILE` has to be able to be one.

## 1. Say when two tiles are equal

Write `is_eq`, so that two tiles are equal when they have the same row and the same column.
A tile is not equal to anything that is not a tile.

```sather
#TILE(1, 2) = #TILE(1, 2)
-- => true
#TILE(1, 2) = #TILE(2, 1)
-- => false
#TILE(1, 2) = 12
-- => false
```

## 2. Give a tile a hash

Write `hash`, and mark `TILE` as promising `$HASH`.

Equal tiles must have the same hash.
No two of the mosaic's sixteen positions should share one.

```sather
#TILE(1, 2).hash = #TILE(1, 2).hash
-- => true
#TILE(1, 2).hash = #TILE(2, 1).hash
-- => false
```

## 3. Lay the tiles

`lay` puts a colour at a position, replacing whatever colour was there.
`colour_at` answers the colour at a position, or `"bare"` if nothing has been laid there.

```sather
floor ::= #MOSAIC;
floor.lay(#TILE(0, 1), "blue");
floor.colour_at(#TILE(0, 1))
-- => "blue"
floor.colour_at(#TILE(3, 3))
-- => "bare"
```

## 4. Keep track of the magpie

`steal` records that the magpie has taken the tile at a position.
`is_gap` says whether a position has been robbed, and `gaps` says how many have.
The magpie may visit any position, whether or not a tile has been laid there.
The magpie sometimes comes back to a position it has already emptied, which makes no new gap.

```sather
floor.steal(#TILE(0, 1));
floor.steal(#TILE(0, 1));
floor.is_gap(#TILE(0, 1))
-- => true
floor.gaps
-- => 1
```
