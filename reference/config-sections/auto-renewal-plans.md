# Auto Renewal Plans Configuration

**Location**: `autoRenewalPlans/[PlanName]/config.json`

Define automatic policy renewal configurations.

## Basic Structure

```json
{
  "displayName": "Standard Auto Renewal",
  "daysBeforeTermEnd": 30,
  "renewalType": "automatic"
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable plan name |
| `daysBeforeTermEnd` | number | Days before term end to initiate renewal |
| `renewalType` | string | Type of renewal process |

## Renewal Types

| Type | Description |
|------|-------------|
| `automatic` | Renews automatically without intervention |
| `manual` | Requires manual approval |
| `disabled` | No automatic renewal |

## Examples

### Standard Auto Renewal
```json
{
  "displayName": "Standard Auto Renewal",
  "daysBeforeTermEnd": 30,
  "renewalType": "automatic"
}
```

### Early Renewal
```json
{
  "displayName": "Early Renewal Plan",
  "daysBeforeTermEnd": 60,
  "renewalType": "automatic"
}
```

### Manual Renewal
```json
{
  "displayName": "Manual Renewal Plan",
  "daysBeforeTermEnd": 45,
  "renewalType": "manual"
}
```

### No Renewal
```json
{
  "displayName": "No Auto Renewal",
  "daysBeforeTermEnd": 0,
  "renewalType": "disabled"
}
```

## Usage

- Referenced by products as `defaultAutoRenewalPlan`
- Triggers renewal workflow at specified days before term end
- Can be overridden at policy level
