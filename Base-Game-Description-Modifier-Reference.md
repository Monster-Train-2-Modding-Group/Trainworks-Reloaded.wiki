# DescriptionModifier

## Table of Contents

- [ArtifactCountScalingModifier](#artifactcountscalingmodifier)
- [CardCountDescriptionModifier](#cardcountdescriptionmodifier)
- [CardPoolCountDescriptionModifier](#cardpoolcountdescriptionmodifier)
- [HistoriansRazorDescriptionModifier](#historiansrazordescriptionmodifier)
- [RelicCountDescriptionModifier](#reliccountdescriptionmodifier)


## ArtifactCountScalingModifier

### Parameters

- `paramInt`: Multiplier

- `paramBool`: Don't count boss relics

- `paramBool2`: Don't count starter artifacts


## CardCountDescriptionModifier

### Parameters

- `paramCharacterSubtype`: Subtype filter

- `paramCardType`: Card type filter

- `paramInt`: Divisor, ignored if <= 0


## CardPoolCountDescriptionModifier

### Parameters

- `paramCardPool`: Card pool to count cards from

- `paramInt`: Divisor, ignored if <= 0


## HistoriansRazorDescriptionModifier

### Parameters

- `paramInt`: Base amount (should be 10) the number of valid artifacts is subtracted from this value.


## RelicCountDescriptionModifier

### Parameters

- `paramBool`: Don't include boss relics in count.

- `paramBool2`: Don't include starter relics in count.
