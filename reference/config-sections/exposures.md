# Exposures Configuration

**Location**: `exposures/[ExposureName]/config.json`

Define individual exposure units that can have coverages.

## Basic Structure

```json
{
  "displayName": "Exposure Display Name",
  "abstract": false,
  "contents": ["CoverageName!", "CoverageName?"],
  "coverageTerms": ["TermName"],
  "charges": ["Premium"],
  "data": {
    "exposureType": {
      "type": "string",
      "displayName": "Exposure Type",
      "options": ["Building", "Contents", "Equipment", "Vehicle"]
    },
    "exposureValue": {
      "type": "decimal",
      "displayName": "Exposure Value",
      "min": "1000"
    }
  }
}
```

## Contents Quantifiers

| Suffix | Description | Example |
|--------|-------------|---------|
| ! | Required, auto-created | "Liability!" |
| ? | Optional | "Collision?" |
| (none) | Required, manual | "Coverage" |
| + | One or more | "SubExposure+" |
| * | Zero or more | "AdditionalCoverage*" |

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable exposure name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `contents` | array | Coverages this exposure can have |
| `coverageTerms` | array | Coverage terms at exposure level |
| `charges` | array | Charge types for this exposure |
| `data` | object | Exposure-specific data fields |

## Examples

### Vehicle Exposure
```json
{
  "displayName": "Vehicle",
  "contents": ["Liability!", "Collision?", "Comprehensive?", "Uninsured?"],
  "data": {
    "vin": { "type": "string", "displayName": "VIN", "maxLength": 17 },
    "vehicleYear": { "type": "decimal", "displayName": "Year", "min": "1900", "max": "2030" },
    "vehicleMake": { "type": "string", "displayName": "Make", "maxLength": 50 },
    "vehicleModel": { "type": "string", "displayName": "Model", "maxLength": 50 },
    "vehicleValue": { "type": "decimal", "displayName": "Value", "min": "0" }
  },
  "abstract": false
}
```

### Building Exposure
```json
{
  "displayName": "Building",
  "contents": ["BuildingCoverage!", "BusinessPersonalProperty?", "BusinessIncome?"],
  "coverageTerms": ["BuildingLimit", "Deductible"],
  "data": {
    "buildingNumber": { "type": "decimal", "displayName": "Building #" },
    "buildingValue": { "type": "decimal", "displayName": "Building Value", "min": "0" },
    "constructionType": {
      "type": "string",
      "displayName": "Construction Type",
      "options": ["Frame", "Masonry", "Steel", "Concrete"]
    },
    "sprinklered": { "type": "string", "displayName": "Sprinklered", "options": ["Yes", "No"] }
  },
  "abstract": false
}
```

### Location Exposure
```json
{
  "displayName": "Location",
  "contents": ["PropertyDamage?", "Liability?", "MedicalPayments?"],
  "data": {
    "address": { "type": "string", "displayName": "Address", "maxLength": 200 },
    "city": { "type": "string", "displayName": "City", "maxLength": 100 },
    "state": { "type": "string", "displayName": "State", "maxLength": 2 },
    "zip": { "type": "string", "displayName": "ZIP", "maxLength": 10 }
  },
  "abstract": false
}
```

### Abstract Base Exposure
```json
{
  "displayName": "Base Vehicle",
  "data": {
    "vin": { "type": "string", "displayName": "VIN", "maxLength": 17 }
  },
  "abstract": true
}
```

### Exposure Extending Base
```json
{
  "displayName": "Personal Vehicle",
  "extend": "BaseVehicle",
  "contents": ["PersonalAutoLiability!", "Collision?"],
  "data": {
    "personalUsePercentage": { "type": "decimal", "displayName": "Personal Use %", "min": "0", "max": "100" }
  },
  "abstract": false
}
```
