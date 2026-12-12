# Instructions

A juice bar makes every drink on its menu the same way: a blend of fruits, poured into a cup.
Each drink only has to say what goes into it.

We have provided you with the partial class `BLEND` and its two stubs, the finished `SUNRISE` drink, and three more classes with placeholder routines.
Replace each class's placeholders with the real body.

## 1. The blend

Write the two routines of `BLEND` using its stubs `name` and `fruits`.
`fruit_count` is how many fruits are in the drink, and `menu_line` is its name and that count.

`SUNRISE` already includes `BLEND` and supplies the stubs, so once `BLEND` works, so does `SUNRISE`:

```sather
SUNRISE::fruit_count
-- => 2
SUNRISE::menu_line
-- => "Sunrise: 2 fruits"
```

## 2. The green giant

`GREEN_GIANT` is made with kiwi, apple, lime and pear.
Have it include `BLEND` and supply only the stubs, replacing the placeholders.

```sather
GREEN_GIANT::fruit_count
-- => 4
GREEN_GIANT::menu_line
-- => "Green Giant: 4 fruits"
```

## 3. The cup

Every drink costs a cent for each millilitre of its cup, plus 50 cents for each fruit in it.

Write the partial class `CUP` with two stubs, `ml : INT` and `fruit_count : INT`, and a `price_cents` built on them.

Then write `TROPICAL`, made with pineapple, mango and passionfruit in a 400 ml cup.
It includes both `BLEND` and `CUP`, and supplies `name`, `fruits` and `ml`.
It does not write `fruit_count`: `BLEND` brings in the one that `CUP`'s stub asks for.

```sather
TROPICAL::fruit_count
-- => 3
TROPICAL::menu_line
-- => "Tropical: 3 fruits"
TROPICAL::price_cents
-- => 550
```
