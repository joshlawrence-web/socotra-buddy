# Quantifiers Reference

Quantifiers control how many instances of elements can exist in your configuration.

## Quantifier Syntax

| Suffix | Name | Count | Created | Example |
|--------|------|-------|---------|---------|
| (none) | Required | Exactly 1 | Manual | `"Liability"` |
| ! | Automatic | Exactly 1 | Auto | "BasicCoverage!" |
| ? | Optional | 0 or 1 | Manual | "Collision?" |
| * | Zero-Plus | 0+ | Manual | "AdditionalDrivers*" |
| + | One-Plus | 1+ | Manual | "Vehicle+" |

## Usage Examples

### In Product Contents
```json
"contents": [
  "Liability",           // Required, user must add
  "BasicCoverage!",      // Required, auto-created
  "Collision?",          // Optional
  "AdditionalInsured*",  // Zero or more
  "Vehicle+"             // At least one required
]
```

### In Exposure Contents
```json
"contents": [
  "PropertyDamage!",     // Auto-created with exposure
  "ExtendedCoverage?"    // User can optionally add
]
```

## Rules for Automatic Elements (!)

Elements marked with ! are created automatically. They **MUST**:

1. **Have no required fields without defaults**
   - All data fields must be optional (type: "string?") OR have defaults

2. **Have no required coverage terms without defaults**
   - Coverage terms must be optional ("TermName?") OR have default options (*)

3. **Meet same criteria for any sub-elements**
   - Any nested contents must also be auto-creatable

### Valid Automatic Coverage
```json
"coverages": {
  "BasicLiability": {
    "displayName": "Basic Liability",
    "coverageTerms": ["LiabilityLimit!"],  // Has default
    "abstract": false
  }
},
"coverageTerms": {
  "LiabilityLimit": {
    "type": "limit",
    "options": {
      "*standard": { "displayName": "$100,000", "value": 100000 }
    }
  }
}
```

### Invalid Automatic Coverage
```json
"coverages": {
  "CustomCoverage": {
    "displayName": "Custom Coverage",
    "data": {
      "customValue": {
        "type": "decimal",  // Required field, no default!
        "min": "0"
      }
    }
  }
}
// Cannot use "CustomCoverage!" because it has required data
```

## Common Patterns

### Simple Product (Direct Coverages)
```json
"products": {
  "TravelInsurance": {
    "contents": ["TripCancellation!", "MedicalEmergency!", "BaggageLoss?"]
  }
}
```

### Complex Product (With Policy Lines)
```json
"products": {
  "CommercialProperty": {
    "contents": ["PropertyLine+", "LiabilityLine?"]
  }
},
"policyLines": {
  "PropertyLine": {
    "contents": ["Location+"]
  }
}
```

### Exposure with Multiple Coverages
```json
"exposures": {
  "Vehicle": {
    "contents": ["Liability!", "Collision?", "Comprehensive?", "Uninsured?"]
  }
}
```
