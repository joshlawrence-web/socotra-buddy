# Exposure Groups Configuration

**Location**: `exposureGroups/[ExposureGroupName]/config.json`

Define groups of exposures for organizing complex products.

## Basic Structure

```json
{
  "displayName": "Exposure Group Display Name",
  "abstract": false,
  "contents": ["ExposureName+", "ExposureName*"],
  "coverageTerms": ["GroupLevelTerm"],
  "charges": ["Premium"],
  "data": {
    "groupField": {
      "type": "string",
      "displayName": "Group Field"
    }
  }
}
```

## Contents Quantifiers

| Suffix | Description | Example |
|--------|-------------|---------|
| + | One or more required | "Building+" |
| * | Zero or more | "Equipment*" |
| ? | Optional (0-1) | "Vehicle?" |
| (none) | Exactly one required | `"Building"` |

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable group name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `contents` | array | Exposures this group contains |
| `coverageTerms` | array | Coverage terms at group level |
| `charges` | array | Charge types for this group |
| `data` | object | Group-specific data fields |

## Usage

- Groups related exposures together
- Useful for multi-location commercial policies
- Can have its own data fields at the group level
- Referenced by products or policy lines in their `contents`

## Examples

### Location Group (Contains Buildings)
```json
{
  "displayName": "Location",
  "contents": ["Building+"],
  "data": {
    "locationNumber": { "type": "decimal", "displayName": "Location Number" },
    "address": { "type": "string", "displayName": "Address", "maxLength": 200 },
    "city": { "type": "string", "displayName": "City", "maxLength": 100 },
    "state": { "type": "string", "displayName": "State", "maxLength": 2 },
    "zip": { "type": "string", "displayName": "ZIP", "maxLength": 10 }
  },
  "abstract": false
}
```

### Vehicle Group
```json
{
  "displayName": "Vehicle Schedule",
  "contents": ["Vehicle+"],
  "data": {
    "fleetName": { "type": "string", "displayName": "Fleet Name", "maxLength": 100 },
    "garageLocation": { "type": "string", "displayName": "Garage Location", "maxLength": 200 }
  },
  "abstract": false
}
```

### Equipment Group
```json
{
  "displayName": "Equipment Schedule",
  "contents": ["Equipment*", "MobileEquipment*"],
  "coverageTerms": ["EquipmentBlanketLimit"],
  "data": {
    "scheduleType": {
      "type": "string",
      "displayName": "Schedule Type",
      "options": ["Scheduled", "Blanket"]
    }
  },
  "abstract": false
}
```

## Hierarchy Example

```
Product
└── Location (Exposure Group)
    ├── locationNumber
    ├── address
    └── Building (Exposure) [1+]
        ├── buildingValue
        └── Coverages
```
