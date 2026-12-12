# Instructions

Your task is to work out the fewest moves needed to solve the Tower of Hanoi puzzle.

The puzzle starts with a pile of discs on one peg, the largest at the bottom and each disc smaller than the one below it.
The goal is to move the whole pile to another peg, following two rules:

- Move one disc at a time, taking it from the top of one peg and putting it on top of another.
- Never put a disc on top of a smaller one.

## Three pegs

To move a pile of `n` discs, first move the top `n - 1` discs out of the way onto the spare peg.
Then move the largest disc, and then move the `n - 1` discs back on top of it.

## Four pegs

With an extra peg there are more choices.
Pick a number `k` of the smaller discs, from 1 to `n - 1`, and move them out of the way using all four pegs.
Then move the remaining `n - k` larger discs using only three pegs, because the peg holding the smaller discs can't be used.
Then move the `k` smaller discs back on top, using all four pegs again.

Different values of `k` take different numbers of moves, and the answer is the smallest of them.
For example, with 4 discs and 4 pegs, the fewest moves is 9.

Using no discs at all takes no moves.
