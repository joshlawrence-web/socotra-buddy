# Coverage Terms Configuration

**Location**: `coverageTerms/[TermName]/config.json`

Define limits, deductibles, and other coverage parameters.

Coverage terms can use either **options** (finite set) or **value** (flexible input), but not both.

## Options-based Coverage Term

```json
{
  "type": "limit",
  "displayName": "Liability Limit",
  "options": {
    "PAL100_000": {
      "displayName": "$100,000",
      "value": 100000
    },
    "PAL250_000": {
      "displayName": "$250,000",
      "value": 250000
    },
    "*PAL500_000": {
      "displayName": "$500,000",
      "value": 500000
    }
  }
}
```

**Note:** Prefix option name with * to mark as default.

## Value-based Coverage Term

```json
{
  "type": "deductible",
  "displayName": "Computed Deductible",
  "value": {
    "type": "decimal",
    "min": "500",
    "max": "10000"
  }
}
```

## No-value Coverage Term

```json
{
  "type": "deductible",
  "displayName": "Special Deductible"
}
```

## Coverage Term Types

| Type | Purpose |
|------|---------|
| `limit` | Coverage limits |
| `deductible` | Deductible amounts |

## Value Data Types

| Type | Description |
|------|-------------|
| `decimal` | Numeric values (use this, NOT integer) |
| `string` | Text values |
| `boolean` | True/false values |

## Default Options

Prefix option names with * to make them the default:

```json
"options": {
  "low": { "displayName": "$250", "value": 250 },
  "*standard": { "displayName": "$500", "value": 500 },
  "high": { "displayName": "$1000", "value": 1000 }
}
```

## Examples

### Deductible with Options
```json
{
  "type": "deductible",
  "displayName": "Collision Deductible",
  "options": {
    "ded250": { "displayName": "$250", "value": 250 },
    "*ded500": { "displayName": "$500", "value": 500 },
    "ded1000": { "displayName": "$1,000", "value": 1000 },
    "ded2500": { "displayName": "$2,500", "value": 2500 }
  }
}
```

### Limit with Value Range
```json
{
  "type": "limit",
  "displayName": "Building Coverage Limit",
  "value": {
    "type": "decimal",
    "min": "10000",
    "max": "10000000"
  }
}
```

### Percentage-based Deductible
```json
{
  "type": "deductible",
  "displayName": "Wind/Hail Deductible",
  "options": {
    "*percent1": { "displayName": "1%", "value": 0.01 },
    "percent2": { "displayName": "2%", "value": 0.02 },
    "percent5": { "displayName": "5%", "value": 0.05 }
  }
}
```

### Limit with Tag
```json
{
  "type": "limit",
  "displayName": "Combined Limit",
  "options": {
    "cv100300": { "displayName": "100/300", "value": 400, "tag": "100/300" },
    "*cv250500": { "displayName": "250/500", "value": 750, "tag": "250/500" },
    "cv500_1m": { "displayName": "500/1M", "value": 1500, "tag": "500/1000" }
  }
}
```
