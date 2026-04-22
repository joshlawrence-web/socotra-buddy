# Policy Lines Configuration

**Location**: `policyLines/[PolicyLineName]/config.json`

Define policy line structures that group exposures and coverages.

## Basic Structure

```json
{
  "displayName": "Policy Line Display Name",
  "abstract": false,
  "contents": ["ExposureGroupName+", "ExposureName*"],
  "coverageTerms": ["TermName"],
  "charges": ["Premium", "Fee"],
  "data": {
    "lineField": {
      "type": "string",
      "displayName": "Line Field"
    }
  }
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable line name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `contents` | array | Exposure groups, exposures, or coverages |
| `coverageTerms` | array | Coverage terms at line level |
| `charges` | array | Charge types for this line |
| `data` | object | Line-specific data fields |

## Usage

- Organizes exposures into logical business lines
- Can contain exposure groups, exposures, or direct coverages
- Provides structure for complex commercial policies
- Optional for simple products (use direct coverages instead)

## When to Use Policy Lines

**Use policy lines when:**
- Product has multiple distinct coverage sections
- Different lines have different exposures/coverages
- Complex commercial products (e.g., BOP, Commercial Package)

**Skip policy lines when:**
- Simple personal lines products
- Single coverage type products
- Product has direct coverages without exposures

## Examples

### Property Line
```json
{
  "displayName": "Property Line",
  "contents": ["Location+"],
  "coverageTerms": ["PropertyDeductible"],
  "charges": ["Premium"],
  "abstract": false
}
```

### Liability Line
```json
{
  "displayName": "General Liability Line",
  "contents": ["LiabilityExposure*", "BodilyInjury?", "PropertyDamage?"],
  "coverageTerms": ["LiabilityLimit", "LiabilityDeductible"],
  "charges": ["Premium"],
  "data": {
    "retroactiveDate": { "type": "date", "displayName": "Retroactive Date" }
  },
  "abstract": false
}
```

### Cyber Line
```json
{
  "displayName": "Cyber Liability Line",
  "contents": ["DataBreach!", "NetworkSecurity?", "CyberExtortion?"],
  "coverageTerms": ["CyberLimit!", "CyberRetention!"],
  "charges": ["Premium"],
  "abstract": false
}
```

### Commercial Auto Line
```json
{
  "displayName": "Commercial Auto Line",
  "contents": ["Vehicle+"],
  "coverageTerms": ["AutoLiabilityLimit", "AutoDeductible"],
  "charges": ["Premium"],
  "data": {
    "fleetSize": { "type": "decimal", "displayName": "Fleet Size", "min": "1" },
    "radiusOfOperation": {
      "type": "string",
      "displayName": "Radius of Operation",
      "options": ["Local", "Regional", "National"]
    }
  },
  "abstract": false
}
```

## Product with Multiple Lines

```json
{
  "displayName": "Business Owner's Policy",
  "contents": ["PropertyLine!", "LiabilityLine!"],
  "coverageTerms": ["PolicyDeductible!"],
  "charges": ["Premium", "PolicyFee"],
  "abstract": false
}
```
