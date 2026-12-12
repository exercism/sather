# Instructions append

## The routines

`#ROBOT_NAME` makes a robot, which has its name from the start.
`name` answers it, and `reset` wipes it and gives the robot a new one.

No two robots may have the same name at the same time.
The names in use belong to no one robot, so keep them in a `shared` attribute.

## Forgetting every name

`ROBOT_NAME::forget_all` is called on the class, with no robot.
It forgets every name handed out so far, so that all of them can be used again.
The tests call it before each group of checks.

## Random numbers

`RND::uniform` answers a random `FLTD` that is at least 0 and less than 1.
Multiply it and throw the fraction away for a random whole number:

```sather
(RND::uniform * 6.0d).floor.int      -- 0, 1, 2, 3, 4 or 5
```
