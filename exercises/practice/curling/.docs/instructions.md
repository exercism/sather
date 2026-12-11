# Instructions

Your task is to keep the score of a game of curling between two teams, `"red"` and `"yellow"`.

A `STONE` is a stone at rest: its team, and where it lies.
The position is `x` and `y`, in whole centimetres from the button.
The `STONE` class is given to you complete.

A `CURLING` game is made with the name of the team that has the hammer in the first end.
After each end it is handed the stones left on the ice.

## The house

A stone is in the house if its centre is no more than 197 cm from the button.
That is the 183 cm radius of the outer ring, plus the stone's own radius of about 14 cm, because a stone that touches the ring counts.

Stones outside the house play no part in the scoring.

## Shot order

`shot_order` takes the stones on the ice and answers the ones in the house, nearest the button first.
The array it is handed must be left as it was.

No two stones in the tests for `shot_order` are the same distance from the button.

## Scoring an end

`play_end` takes the stones on the ice at the end of an end, and scores it.

- Only one team scores in an end: the team with the stone nearest the button.
- That team scores one point for each of its stones in the house that is nearer the button than the other team's nearest stone.
- If the other team has no stone in the house, every stone the scoring team has in the house counts.
- If there are no stones in the house, nobody scores.
  This is a blank end.
- If each team's nearest stone is exactly the same distance from the button, nobody scores.

For example, with red stones 10 cm and 30 cm from the button and a yellow stone 20 cm from it, red scores one point.

## The hammer

`hammer` answers the team that has the hammer in the next end.

The team that scores in an end loses the hammer to the other team.
After an end in which nobody scores, the hammer stays where it was.

## The score

- `score` takes a team and answers its total points so far.
- `line_score` takes a team and answers its points in each end played, in order, separated by single spaces, such as `"0 2 0 1"`.
  Before any end has been played it is the empty string.
- `ends_played` answers the number of ends played so far, including blank ends.

## Finishing

A game lasts ten ends.
If the scores are level after ten ends, extra ends are played until one leaves the scores different.

- `is_over` answers whether the game is finished.
- `winner` answers the team with more points.
  If the game is not over, it raises the exception `"game not over"`.
- `play_end` raises the exception `"game over"` if the game is already finished, and the end is not counted.
