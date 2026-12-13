# Instructions append

## The family tree

The family tree is an `FMAP{STR,ARRAY{STR}}` from each parent's name to the names of their children.
Someone with no children is not a key in the map.

## No known relationship

When there is no connection between the two people, `degree_of_separation` returns `-1`.
