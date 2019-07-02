# TL;DR
Model Motion detects **successive pairs of notes** and assigns a value for them.

If it's **harder to execute**, it'll have a **higher multiplier**

# Details
To simplify notation, `1 -> 2` means from `Column 1 to Column 2`. In this, we will talk everything in the context of **7 Key**

## Defining a Motion
A motion is from a note to the next closest note regardless of column, in other words, a successive pair of notes. 

Conditions:
- It must be the **closest pair**
- It must pair with the **following** note
- It can pair with **any column**

## Variables

Motion takes into account a few variables
- **difference** 
- **pair** 
    - **direction**
    - **reflection**
    - **distance**

### difference

Difference is the difference in offset between the 2 pairs of notes.

### pair.direction or pair.weight

There are 4 different directions:
- `across`
means from one hand to another, regardless of column
- `in`
means on the same hand, but the latter note is closer to the thumb than the former
- `out`
means on the same hand, but the latter note is further from the thumb than the former
- `jack`
means on the same column

For each category, there will be a specific weight attached to it, it's user-defined but there's a default if not specified.

### pair.reflection

This defines **on average** how far the pair is from the center.

Imagine the fingers being labelled from 1 to 10. 5.5 is the center.

For example the pair `1 -> 7` will have a reflection value of

`mean(abs(5.5 - 1) + abs(5.5 - 7)) == 3`

### pair.distance

This defines how far the notes are from each other.

So `1 -> 7` will have a distance of `abs(1 - 7) == 6`

## Calculation

In the code:

```
rfls.dist = .data$rfls * 8 + .data$distances,
values = .data$rfls.dist * .data$weights * .data$diffs.invs
```

in other words

```
Values = (Reflection * 8 + Distance) * Weight * Difference
```