# Coverages Configuration

**Location**: `coverages/[CoverageName]/config.json`

Define individual coverage types.

## Basic Structure

```json
{
  "displayName": "Coverage Display Name",
  "abstract": false,
  "charges": ["Premium"],
  "data": {
    "coverageType": {
      "type": "string",
      "displayName": "Coverage Type",
      "options": ["Primary", "Excess", "Umbrella"]
    }
  }
}
```

## Optional Properties

```json
{
  "extend": "BaseCoverageName",
  "defaultSearchable": false,
  "contents": ["SubCoverageName"],
  "coverageTerms": ["LimitTerm", "DeductibleTerm"]
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable coverage name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `data` | object | Coverage-specific data fields |
| `extend` | string | Inherit from another coverage type |
| `charges` | array | Charge types for this coverage |
| `contents` | array | Sub-coverages this coverage can contain |
| `coverageTerms` | array | Coverage terms available |

## Usage

- Referenced by exposures and products via `contents`
- Can include coverage terms (limits, deductibles)
- Can contain sub-coverages for complex structures

## Examples

### Simple Coverage
```json
{
  "displayName": "Collision Coverage",
  "charges": ["Premium"],
  "abstract": false
}
```

### Coverage with Terms
```json
{
  "displayName": "Liability Coverage",
  "coverageTerms": ["LiabilityLimit!", "LiabilityDeductible?"],
  "charges": ["Premium"],
  "abstract": false
}
```

### Coverage with Data Fields
```json
{
  "displayName": "Business Personal Property",
  "charges": ["Premium"],
  "data": {
    "propertyDescription": {
      "type": "string",
      "displayName": "Property Description",
      "maxLength": 500
    },
    "propertyValue": {
      "type": "decimal",
      "displayName": "Property Value",
      "min": "0",
      "max": "10000000"
    }
  },
  "abstract": false
}
```

### Abstract Base Coverage
```json
{
  "displayName": "Base Property Coverage",
  "charges": ["Premium"],
  "data": {
    "valuationType": {
      "type": "string",
      "displayName": "Valuation Type",
      "options": ["Replacement Cost", "Actual Cash Value"]
    }
  },
  "abstract": true
}
```

### Coverage Extending Base
```json
{
  "displayName": "Building Coverage",
  "extend": "BasePropertyCoverage",
  "coverageTerms": ["BuildingLimit!"],
  "abstract": false
}
```
