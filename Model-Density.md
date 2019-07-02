# TL;DR
Model Density calculates density at every offset of the map. The window of search can be manually specified.

# Details

There's not much details on how it works, it works as you'd expect it to, it counts how many notes are there in front of it.

However, different note types can hold a different weight. Long Note Bodies will hold a relative weight according to their length.

## Variables

- **window**
- **types.mapping**

[//]: # (Will need to include how mini.LN scales according to its length here)

### window

Window defines the width of the scanned area. Note that it's not **NPS** as it doesn't divide by it's own length.

### types.mapping

This defines the weight for each type of note.

## Calculation

In the code:

```
values = .data$counts * .data$weights 
```

in other words

```
Values = Counts * Weights
```