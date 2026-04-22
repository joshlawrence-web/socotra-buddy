# Numbering Plans Configuration

**Location**: `numberingPlans/[NumberingPlanName]/config.json`

Define numbering schemes for policies, quotes, and other entities.

## Basic Structure

```json
{
  "displayName": "Numbering Plan Display Name",
  "format": "\\P\\O\\L-########",
  "initialCoreNumber": "10000001"
}
```

## Optional Properties

```json
{
  "copyFromQuote": false,
  "initialQuoteCoreNumber": "100001",
  "quoteNumberFormat": "QUOTE-######"
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable plan name |
| `format` | string | Number format pattern |
| `initialCoreNumber` | string | Starting number for sequence |
| `copyFromQuote` | boolean | Copy policy number from quote |
| `initialQuoteCoreNumber` | string | Starting number for quotes |
| `quoteNumberFormat` | string | Format pattern for quotes |

## Format String Syntax

| Pattern | Description |
|---------|-------------|
| `#` | Sequential number digit |
| `\\` | Escape literal character |
| `{product}` | Product-specific prefix |

## Examples

### Simple Policy Numbering
```json
{
  "displayName": "Policy Number Plan",
  "format": "\\P\\O\\L-########",
  "initialCoreNumber": "10000001"
}
```

### Product-Specific Numbering
```json
{
  "displayName": "Common Policy Numbering Plan",
  "copyFromQuote": true,
  "format": "{product}-######",
  "initialCoreNumber": "100001"
}
```

### Account Numbering
```json
{
  "displayName": "Account Numbering Plan",
  "format": "\\A\\C\\C-########",
  "initialCoreNumber": "10000001"
}
```

### Quote and Policy Numbering
```json
{
  "displayName": "Full Numbering Plan",
  "format": "\\P\\O\\L-########",
  "initialCoreNumber": "10000001",
  "quoteNumberFormat": "\\Q\\T-########",
  "initialQuoteCoreNumber": "10000001",
  "copyFromQuote": false
}
```

### Invoice Numbering
```json
{
  "displayName": "Invoice Numbering Plan",
  "format": "\\I\\N\\V-########",
  "initialCoreNumber": "10000001"
}
```

## Usage with Products

When using `{product}` placeholder, set `numberingString` on the product:

```json
{
  "displayName": "Auto Insurance",
  "numberingPlan": "CommonNumberingPlan",
  "numberingString": "AUTO",
  ...
}
```

Result: `AUTO-100001`, `AUTO-100002`, etc.

## Best Practices

1. Use enough `#` symbols for expected volume
2. InvoiceNumbering should be added to the Accoutn definition not the global settings
3. Use `{product}` for multi-product tenants
4. Set `copyFromQuote: true` for quote-to-policy workflows
