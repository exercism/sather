# Instructions

You are running the badge desk on the first morning of a school camp.
Every camper gets a badge with their name and a number on it.
The numbers go up one at a time, so no two campers have the same one.

No single badge can keep the count of badges handed out.
It belongs to the `BADGE` class as a whole.

The stub gives you the class, its two attribute declarations, and a placeholder for each routine that you replace with the real body.
Declare the shared attributes you need yourself.

## 1. Open the badge desk

`reset` puts the desk back to how it is at the start of a camp: no badges handed out, and the camp's name set to `"Camp"`.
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

## 3. Name the camp

`set_camp` takes the camp's name, and every badge shows it from then on, including the badges already handed out.
`label` answers what is printed on a badge: the camp's name, a `#` and the badge's number, then the camper's name.

```sather
BADGE::reset;
mia ::= #BADGE("Mia");
mia.label
-- => "Camp #1 Mia"
BADGE::set_camp("Lake Eildon");
mia.label
-- => "Lake Eildon #1 Mia"
```

The spaces are exactly as shown.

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
