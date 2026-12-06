# Instructions

You are the tactician on a yacht in the Sydney to Hobart race. You are off
the south coast of New South Wales, with Bass Strait ahead. Three people
keep calling out where the other yachts and the headlands are:

- The **radio** passes on positions from the race's radio relay ship. The
  relay ship keeps it short: a distance in nautical miles and a compass
  point, `"north"`, `"east"`, `"south"` or `"west"`. Nothing in between.
- The **navigator** gives a distance in nautical miles and a bearing in
  degrees. The distance is from the *last fix*, the last place the
  navigator marked on the chart. The bearing goes clockwise from north, so
  `0` is north, `90` is east, `180` is south and `270` is west.
- The **bowman**, at the front of the yacht, gives a distance and one of
  `"ahead"`, `"starboard"` (right), `"behind"` or `"port"` (left). These
  depend on which way the yacht is pointing, its *heading*. The helmsman
  calls out the heading each time it changes.

Every call-out goes in the log just as it was said, so the routines that
read the log take a `$OB`. If someone shouts `"southerly buster coming"`,
that goes in the log too.

The stub gives you:

- a class for each kind of call-out: `CARDINAL`, `POLAR` and `RELATIVE`;
- a `POINT`, a spot on the chart, with `east` and `north`;
- a `BASS_BEARINGS` class.

Each routine you need to write has `raise "unimplemented";` as its body.
Replace that with your code.

## 1. Same direction

`CARDINAL` is marked `< $IS_EQ`, so its `is_eq` can be handed any object at
all. It answers true only for another `CARDINAL` with the same distance and
the same direction. Anything else is not equal, even a string that says the
same thing.

```sather
#CARDINAL(3.0d, "north") = #CARDINAL(3.0d, "north")
-- => true
#CARDINAL(3.0d, "north") = #POLAR(3.0d, 0.0d)
-- => false
#CARDINAL(3.0d, "north") = "north"
-- => false
```

## 2. Same call-out

Write `is_eq` for `POLAR` and `RELATIVE` in the same way.

- Two `POLAR`s are equal when they have the same magnitude and the same
  bearing.
- Two `RELATIVE`s are equal when they have the same distance and the same
  side.

```sather
#POLAR(10.0d, 90.0d) = #POLAR(10.0d, 90.0d)
-- => true
#POLAR(5.0d, 90.0d) = #RELATIVE(5.0d, "starboard")
-- => false
```

## 3. Plot it

Now put every call-out on the chart. `plot` takes a call-out and the
yacht's heading in degrees. It answers a `POINT`: how many nautical miles
`east` and `north` of the last fix.

- A `CARDINAL` is its distance in its direction. Three miles north is
  `(0, 3)`, east is `(3, 0)`, south is `(0, -3)` and west is `(-3, 0)`.
- A `POLAR` uses sine and cosine. They need the bearing in radians, not
  degrees:

  ```
  east  = magnitude * sin(bearing in radians)
  north = magnitude * cos(bearing in radians)
  ```

- A `RELATIVE` works like a `POLAR`. Its bearing is the heading plus an
  extra amount for the side: `"ahead"` adds 0, `"starboard"` 90,
  `"behind"` 180 and `"port"` 270.
- Anything else is not a position. It goes at `(0, 0)`.

Only the bowman's call-outs use the heading.

```sather
BASS_BEARINGS::plot(#CARDINAL(3.0d, "north"), 0.0d)
-- => (0, 3)
BASS_BEARINGS::plot(#POLAR(10.0d, 30.0d), 0.0d)
-- => (5, 8.66025)
BASS_BEARINGS::plot(#RELATIVE(10.0d, "ahead"), 30.0d)
-- => (5, 8.66025)
BASS_BEARINGS::plot("southerly buster coming", 0.0d)
-- => (0, 0)
```

## 4. Flip

`flipped` answers a new call-out of the same kind, pointing the opposite
way:

- `CARDINAL`: north and south swap, and east and west swap. The distance
  stays the same.
- `POLAR`: the bearing turns by 180 degrees. Keep it below 360.
- `RELATIVE`: ahead and behind swap, and starboard and port swap.

Anything else comes back unchanged.

```sather
#CARDINAL(3.0d, "south") = BASS_BEARINGS::flipped(#CARDINAL(3.0d, "north"))
-- => true
#POLAR(10.0d, 45.0d) = BASS_BEARINGS::flipped(#POLAR(10.0d, 225.0d))
-- => true
#RELATIVE(5.0d, "behind") = BASS_BEARINGS::flipped(#RELATIVE(5.0d, "ahead"))
-- => true
```

## 5. Add bearings

`add_bearings` takes two call-outs and the heading. It answers where you
end up if you sail along the first one and then the second. Any mix of
call-outs works. Something that is not a position adds nothing.

```sather
BASS_BEARINGS::add_bearings(#CARDINAL(3.0d, "north"),
                            #CARDINAL(4.0d, "east"), 0.0d)
-- => (4, 3)
```
