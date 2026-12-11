# Instructions append

## Errors

`roll` and `score` raise a `STR` when they cannot do what is asked:

| Message | When |
| --- | --- |
| `"Negative roll is invalid"` | `roll` is given a negative number |
| `"Pin count exceeds pins on the lane"` | `roll` is given more pins than are standing |
| `"Cannot roll after game is over"` | `roll` is called on a finished game |
| `"Score cannot be taken until the end of the game"` | `score` is called on an unfinished game |
