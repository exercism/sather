# Hints

## 1. Same direction

- `other` is a `$OB`, so `other.direction` will not compile yet.
  First use a `typecase` to check that `other` is a `CARDINAL`.
- Inside the `when CARDINAL` arm, `other` is a `CARDINAL`.
  Compare the two distances and the two directions, joined with `and`.
- The `else` arm gives the answer for everything that is not a `CARDINAL`.

## 2. Same call-out

- These look just like task 1.
  Change the class in the `when`, and the attributes you compare.

## 3. Plot it

- Use one `typecase` on the call-out, with an arm for each of the three classes.
- In the `CARDINAL` arm, a `case` on the direction picks whether the distance goes into `east` or `north`, and whether it is negative.
- `FLTD::pi` is π.
  To turn degrees into radians, multiply by π and divide by 180.
  Then use `.sin` and `.cos`.
- In the `RELATIVE` arm, you can make a `POLAR` and call `plot` on it.
  Then you only write the sine and cosine once.
- After the `typecase`, return `#POINT(0.0d, 0.0d)`.
  Anything that no arm handled, like a remark or a direction nobody knows, ends up there.

## 4. Flip

- Another `typecase`.
  Each arm makes a new call-out of the same kind.
- A bearing plus 180 can be 360 or more.
  `.mod(360.0d)` brings it back below 360.

## 5. Add bearings

- `plot` already handles every kind of call-out, so you do not need a `typecase` here.
  Plot both, then add the two `east`s together and the two `north`s together.
