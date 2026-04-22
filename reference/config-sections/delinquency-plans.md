# Delinquency Plans Configuration

**Location**: `delinquencyPlans/[PlanName]/config.json`

Define how to handle non-payment situations.

## Basic Structure

```json
{
  "displayName": "Standard Delinquency Plan",
  "gracePeriodDays": 30,
  "cancellationNoticeDays": 10,
  "cancellationEffectiveDays": 15
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable plan name |
| `gracePeriodDays` | number | Days before delinquency actions begin |
| `cancellationNoticeDays` | number | Days notice before cancellation |
| `cancellationEffectiveDays` | number | Days after notice cancellation takes effect |

## Examples

### Standard Delinquency Plan
```json
{
  "displayName": "Standard Delinquency Plan",
  "gracePeriodDays": 30,
  "cancellationNoticeDays": 10,
  "cancellationEffectiveDays": 15
}
```

### Lenient Delinquency Plan
```json
{
  "displayName": "Lenient Delinquency Plan",
  "gracePeriodDays": 45,
  "cancellationNoticeDays": 15,
  "cancellationEffectiveDays": 30
}
```

### Strict Delinquency Plan
```json
{
  "displayName": "Strict Delinquency Plan",
  "gracePeriodDays": 15,
  "cancellationNoticeDays": 5,
  "cancellationEffectiveDays": 10
}
```

### No Cancellation Plan
```json
{
  "displayName": "No Auto Cancellation",
  "gracePeriodDays": 90,
  "cancellationNoticeDays": 0,
  "cancellationEffectiveDays": 0
}
```

## Delinquency Timeline

1. **Invoice Due Date** - Payment expected
2. **Grace Period Ends** - Delinquency process begins
3. **Cancellation Notice Sent** - Warning to policyholder
4. **Cancellation Effective** - Policy cancelled for non-payment

## Usage

- Referenced by products as `defaultDelinquencyPlan`
- Controls automatic cancellation for non-payment
- Can be overridden at policy level
