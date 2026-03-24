# DescriptionModifier

## Table of Contents

- [ArtifactCountScalingModifier](#artifactcountscalingmodifier)
- [CardCountDescriptionModifier](#cardcountdescriptionmodifier)
- [CardPoolCountDescriptionModifier](#cardpoolcountdescriptionmodifier)
- [HistoriansRazorDescriptionModifier](#historiansrazordescriptionmodifier)
- [RelicCountDescriptionModifier](#reliccountdescriptionmodifier)


## ArtifactCountScalingModifier

### Parameters

- `param_int`: Multiplier

- `param_bool`: Don't count boss relics

- `param_bool_2`: Don't count starter artifacts


## CardCountDescriptionModifier

### Parameters

- `param_subtype`: Subtype filter

- `param_card_type`: Card type filter

- `param_int`: Divisor, ignored if <= 0


## CardPoolCountDescriptionModifier

### Parameters

- `param_card_pool`: Card pool to count cards from

- `param_int`: Divisor, ignored if <= 0


## HistoriansRazorDescriptionModifier

### Parameters

- `param_int`: Base amount (should be 10) the number of valid artifacts is subtracted from this value.


## RelicCountDescriptionModifier

### Parameters

- `param_bool`: Don't include boss relics in count.

- `param_bool_2`: Don't include starter relics in count.
