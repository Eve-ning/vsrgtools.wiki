# TL;DR
Model Stress takes all other models and simulates a player playing the map. Their stress values are due to the other model's values combined through a function.

# Details
Model Stress simulates a stress roadmap with respect to the other models' values. In other words, it's akin to a player playing the map, however, it's unrealistic in terms of stress recovery.

## Variables

- **decay per ms / decay % per s**
- **bin.size**

### decay per ms / decay % per s

As it says, stress will decay per ms **(a constant value)** or will decay by a percentage per ms **(a relative value).**

Currently the relative value is used as it helps avoid too low or too high of **constant** decay with different difficulties

### bin.size

**This doesn't have any relationship with the stress simulation**

This is used to bin the output model (the merged model), it helps trim out extreme values.

## Calculation

It's quite complicated to show exactly how it does it, but you can refer to the source C++ file to see the for loop and its `stress` class.