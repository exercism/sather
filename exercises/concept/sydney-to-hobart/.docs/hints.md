# Hints

## 1. Same heading

- `other` is a `$OB`, so `other.direction` does not compile until you know
  `other` is a `CARDINAL`. A `typecase` with one `when` arm finds out.
- Inside the `when CARDINAL` arm, `other` is a `CARDINAL`, and comparing
  directions is one line.
- The `else` arm is the answer for everything that is not a `CARDINAL`.

## 2. Same call-out

- The same shape as task 1, each with its own class in the `when` and two
  attributes to compare instead of one.

## 3. Plot it

- One `typecase` on the call-out, with an arm for each of the three classes.
- In the `CARDINAL` arm, a `case` on the direction picks the point.
- `FLTD::pi` is π. Degrees times π over 180 is radians, and `.sin` and
  `.cos` want radians.
- The `RELATIVE` arm can make a `POLAR` and `plot` that, rather than doing
  the trigonometry twice.
- Return `#POINT(0.0d, 0.0d)` after the `typecase`, so anything that falls
  out of it, a remark or a direction nobody knows, ends up there.

## 4. Flip

- Another `typecase`, answering a new call-out of the kind it was given.
- Adding 180 to a bearing under 360 gives something under 540. If it is 360
  or more, take 360 off.

## 5. Add bearings

- `plot` already knows what to do with every kind of call-out, so this needs
  no `typecase` at all: plot both and add their `east`s and their `north`s.
