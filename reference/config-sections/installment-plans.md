# Installment Plans Configuration

**Location**: `installmentPlans/[PlanName]/config.json`

Define payment installment schedules.

## Basic Structure

```json
{
  "displayName": "Monthly Installment Plan",
  "anchorMode": "termStartDay",
  "autopayLeadDays": 5,
  "cadence": "monthly",
  "dueLeadDays": 30,
  "generateLeadDays": 45
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable plan name |
| `anchorMode` | string | How to determine payment dates |
| `autopayLeadDays` | number | Days before due for autopay |
| `cadence` | string | Payment frequency |
| `dueLeadDays` | number | Days before payment is due |
| `generateLeadDays` | number | Days before due to generate invoice |
| `maxInstallmentsPerTerm` | number | Maximum installments per term |
| `installmentWeights` | array | Proportion per installment |

## Cadence Options

| Cadence | Description |
|---------|-------------|
| `fullPay` | Single payment |
| `monthly` | Monthly payments |
| `quarterly` | Quarterly payments |
| `semiannually` | Semi-annual payments |
| `annually` | Annual payments |

## Examples

### Full Pay (Single Payment)
```json
{
  "displayName": "Full Pay",
  "anchorMode": "termStartDay",
  "cadence": "fullPay",
  "dueLeadDays": 30,
  "generateLeadDays": 45,
  "maxInstallmentsPerTerm": 1,
  "installmentWeights": [1.0]
}
```

### Monthly Plan
```json
{
  "displayName": "Monthly Plan",
  "anchorMode": "termStartDay",
  "autopayLeadDays": 5,
  "cadence": "monthly"
}
```

### Quarterly Plan
```json
{
  "displayName": "Quarterly Plan",
  "anchorMode": "termStartDay",
  "cadence": "quarterly",
  "dueLeadDays": 30,
  "generateLeadDays": 45
  }
```

### Semi-Annual Plan
```json
{
  "displayName": "Semi-Annual Plan",
  "anchorMode": "termStartDay",
  "cadence": "semiannually",
  "dueLeadDays": 30,
  "generateLeadDays": 45
}
```

### Down Payment Plan
```json
{
  "displayName": "25% Down Monthly",
  "anchorMode": "termStartDay",
  "autopayLeadDays": 5,
  "cadence": "monthly",
  "dueLeadDays": 30,
  "generateLeadDays": 45,
  "maxInstallmentsPerTerm": 10,
  "installmentWeights": [0.25, 0.0833, 0.0833, 0.0833, 0.0833, 0.0833, 0.0833, 0.0833, 0.0833, 0.0837]
}
```