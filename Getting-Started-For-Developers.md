# What is osutools?
It is an **R Lang Package**. Means that it's only accessible if you have something that can run **R Code**.

Many recommend the [RStudio](https://www.rstudio.com/products/rstudio/download/) IDE

# How do I install it?
Run `devtools::install_github("eve-ning/osutools")`

# How do I access the functions?
`library(osutools)` or `require(osutools)` will load the package

# What functions are there?
There are a few functions that you may not need to use and will be deprecated in the future. I'll list those that will likely not be deprecated

## Parsers

| Name | Function Name | Output |
|-|-|-|
| Chart Parse | `chartParse` | `chart` |
| Chart Extract | `chartExtract` | `chart.ext` |

## Models
| Name | Function Name |
|-|-|
| Model Density | `model.density` |
| Model Motion | `model.motion` |
| Model Manipulation | `model.manipulation` |

These models have specific argument requirements, refer to **Parsers** for the correct parsed argument.





