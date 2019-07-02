# TL;DR
Model Manipulation is a suppression model, this means it negatively impacts the rating depending on how manipulatable it is.

# Details

Manipulation works similar to [**Model Density**](Model-Density) as in it looks in front of each note and see how many notes are in front of it.

If the number of notes for each column vary, means it's less manipulatable, vice versa.

## Variables

- **window**
- **bias.suppress**

### window

Window defines the width of the scanned area, the larger the value, the smaller the variance in general

### bias.suppress

Variance is passed through a suppressor, so larger and smaller values come closer to 1.

## Calculation

In the code:

```
values = stats::var(.data$counts)
values = (.data$values - 1) / bias.suppress + 1
```

in other words

```
Values = (Variance(counts) - 1) - Suppress + 1
```