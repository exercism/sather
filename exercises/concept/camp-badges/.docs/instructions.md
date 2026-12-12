# Instructions

You are running the badge desk on the first morning of a mystery camp.
The campers have come on a school trip, and nobody has told them where they are going: the destination is a secret until the leaders reveal it.

Every camper gets a badge with their name and a number on it.
The numbers go up one at a time, so no two campers have the same one.
When a badge is scanned at check-in, a screen shows who it belongs to and which camp they are at.

No single badge can keep the count of badges handed out.
It belongs to the `BADGE` class as a whole.

The stub gives you the class, its two attribute declarations, and a placeholder for each routine that you replace with the real body.
Declare the shared attributes you need yourself.

## 1. Open the badge desk

`reset` puts the desk back to how it is at the start of a camp: no badges handed out, and the camp's name set to `"Mystery Camp"`.
`issued` answers how many badges have been handed out since then.
Both are called on the class, with no badge needed.

```sather
BADGE::reset;
BADGE::issued
-- => 0
```

The tests call `reset` before each group of checks.

## 2. Hand out a badge

`create` takes a camper's name and hands back their badge.
The first badge after a `reset` has the number 1, the next 2, and so on.

```sather
BADGE::reset;
mia ::= #BADGE("Mia");
tane ::= #BADGE("Tane");
mia.number
-- => 1
tane.number
-- => 2
BADGE::issued
-- => 2
```

A badge keeps the number it was given, whatever happens at the desk afterwards.

## 3. Reveal the camp

When the leaders reveal where the camp is, `set_camp` takes its name.
From then on, every badge shows that name when it is scanned, including the badges handed out before the reveal.
`label` answers what the check-in screen shows when a badge is scanned: the camp's name, a `#` and the badge's number, then the camper's name.

```sather
BADGE::reset;
mia ::= #BADGE("Mia");
mia.label
-- => "Mystery Camp #1 Mia"
BADGE::set_camp("Lake Eildon");
mia.label
-- => "Lake Eildon #1 Mia"
```

The spaces are exactly as shown.

Plans can change after a reveal, too: if a storm closes the lake, the camp moves, and `set_camp` is called again with the new name.

## 4. The newest badge

`is_latest` answers whether a badge is the one handed out most recently.

```sather
BADGE::reset;
mia ::= #BADGE("Mia");
mia.is_latest
-- => true
tane ::= #BADGE("Tane");
mia.is_latest
-- => false
```
