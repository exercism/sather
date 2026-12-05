# Instructions

You are the tactician aboard a yacht in the Sydney to Hobart, somewhere off
the south coast of New South Wales with Bass Strait ahead. Three sources are
calling out the position of every rival yacht and headland in sight:

- The **radio** relays positions from the race's radio relay vessel, but
  through so much static that only a compass direction survives:
  `"north"`, `"east"`, `"south"`, `"west"`. Just a heading, no distance.
- The **navigator** speaks in *polar* coordinates from the yacht's last
  fix: a magnitude in nautical miles, and a bearing in degrees clockwise from
  north (so `0` is north, `90` is east, `180` is south, `270` is west).
- The **bowman** speaks in *relative* coordinates: a distance, and one of
  `"ahead"`, `"starboard"`, `"behind"`, `"port"`. Relative bearings are
  measured against *the yacht's current heading*, which the helmsman calls
  out at each change of course.

Each call-out lands in the log as whatever it is, so the routines that read
the log take a `$OB`. A crew member who shouts `"southerly buster coming"`
gets logged too.

The stub gives you a class for each kind of call-out, `CARDINAL`, `POLAR`
and `RELATIVE`, with their attributes and `create`; a `POINT` with `east`
and `north`; and a `SYDNEY_TO_HOBART` class. Each routine you write is a
placeholder to replace with the real body.

## 1. Same heading

`CARDINAL` promises `$IS_EQ`, so its `is_eq` takes any object at all. It
answers true only for another `CARDINAL` with the same direction. Anything
else, whatever it says, is not equal.

```sather
#CARDINAL("north") = #CARDINAL("north")
-- => true
#CARDINAL("north") = #POLAR(1.0d, 0.0d)
-- => false
#CARDINAL("north") = "north"
-- => false
```

## 2. Same call-out

Write `is_eq` for `POLAR` and `RELATIVE` the same way. Two polar call-outs
are equal when both their magnitude and bearing are; two relative ones when
both their distance and side are.

```sather
#POLAR(10.0d, 90.0d) = #POLAR(10.0d, 90.0d)
-- => true
#POLAR(5.0d, 90.0d) = #RELATIVE(5.0d, "starboard")
-- => false
```

## 3. Plot it

Your job is to put every call-out on one chart. `plot` takes a call-out and
the ship's heading in degrees, and answers the `POINT` it puts on the chart:
`east` and `north` in nautical miles from the last fix.

- A `CARDINAL` is one mile in its direction: north is `(0, 1)`, east is
  `(1, 0)`, south `(0, -1)`, west `(-1, 0)`.
- A `POLAR` is worked out from its bearing in radians:

  ```
  east  = magnitude * sin(bearing in radians)
  north = magnitude * cos(bearing in radians)
  ```

- A `RELATIVE` is a polar call-out whose bearing is the heading plus an
  offset for the side: `"ahead"` 0, `"starboard"` 90, `"behind"` 180,
  `"port"` 270.
- Anything else is not a position and goes at `(0, 0)`.

Only the bowman's call-outs depend on the heading.

```sather
SYDNEY_TO_HOBART::plot(#CARDINAL("north"), 0.0d)
-- => (0, 1)
SYDNEY_TO_HOBART::plot(#POLAR(10.0d, 30.0d), 0.0d)
-- => (5, 8.66025)
SYDNEY_TO_HOBART::plot(#RELATIVE(10.0d, "ahead"), 30.0d)
-- => (5, 8.66025)
SYDNEY_TO_HOBART::plot("southerly buster coming", 0.0d)
-- => (0, 0)
```

## 4. Flip

`flipped` answers a call-out pointing the opposite way, of the same kind:

- for a `CARDINAL`: north and south swap, east and west swap;
- for a `POLAR`: the bearing turns by 180 degrees, staying under 360;
- for a `RELATIVE`: ahead and behind swap, starboard and port swap.

Anything else is answered as it is.

```sather
#CARDINAL("south") = SYDNEY_TO_HOBART::flipped(#CARDINAL("north"))
-- => true
#POLAR(10.0d, 45.0d) = SYDNEY_TO_HOBART::flipped(#POLAR(10.0d, 225.0d))
-- => true
#RELATIVE(5.0d, "behind") = SYDNEY_TO_HOBART::flipped(#RELATIVE(5.0d, "ahead"))
-- => true
```

## 5. Add bearings

`add_bearings` takes two call-outs and the heading, and answers the point
you reach by following one and then the other. It works for any mix of
call-outs, and something that is not a position adds nothing.

```sather
SYDNEY_TO_HOBART::add_bearings(#CARDINAL("north"), #CARDINAL("east"), 0.0d)
-- => (1, 1)
```
