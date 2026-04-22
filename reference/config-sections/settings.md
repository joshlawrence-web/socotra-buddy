# Root Configuration (Settings)

**Location**: `socotra-config/config.json`

Global settings for the entire tenant configuration.

## Essential Settings

```json
{
  "defaultCurrency": "USD",
  "defaultTimeZone": "America/New_York",
  "defaultTermDuration": 12,
  "defaultDurationBasis": "months",
  "defaultInstallmentPlan": "Standard",
  "defaultAutoRenewalPlan": "Standard",
  "defaultDelinquencyPlan": "Standard",
  "defaultExcessCreditPlan": "Standard",
  "defaultInvoiceDocument": "StandardInvoice",
  "defaultShortfallTolerancePlan": "Standard",
  "defaultSearchable": false,
  "enableEntityAnonymization": false,
  "enableSerialInvoiceNumbering": false,
  "contactRoles": ["Agent", "Broker", "Adjuster", "Underwriter"],
  "lossCategories": ["Property", "Liability", "Casualty", "Auto"],
  "customFonts": []
}
```

## Data Access Control

```json
{
  "dataAccessControl": {
    "enabled": false,
    "dataMasking": false,
    "account": {
      "fields": []
    },
    "policy": {
      "fields": []
    }
  }
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `defaultCurrency` | string | Default currency (e.g., "USD") |
| `defaultTimeZone` | string | Default timezone |
| `defaultTermDuration` | number | Default policy term length |
| `defaultDurationBasis` | string | Term duration unit (months/years) |
| `defaultInstallmentPlan` | string | Default payment plan |
| `defaultSearchable` | boolean | Default searchability |
| `contactRoles` | array | Available contact roles |
| `lossCategories` | array | Available loss/claim categories |

## Duration Basis Options

| Value | Description |
|-------|-------------|
| `months` | Term measured in months |
| `years` | Term measured in years |
| `days` | Term measured in days |

### Best Practice: Align Duration with Rating

The duration basis should match how premiums are calculated and presented:

| Market Convention | Duration Basis | Term Duration | Rating Approach |
|-------------------|----------------|---------------|-----------------|
| Annual premium (EU, UK) | `years` | `1` | Rate tables contain annual rates |
| Monthly premium (US) | `months` | `12` or `6` | Rate tables contain monthly rates |

This ensures the rating plugin's rate values align with the policy term calculation.

## Examples

### Minimal Configuration
```json
{
  "defaultCurrency": "USD",
  "defaultTimeZone": "America/New_York",
  "defaultTermDuration": 12,
  "defaultDurationBasis": "months"
}
```

### Full Configuration
```json
{
  "defaultCurrency": "USD",
  "defaultTimeZone": "America/New_York",
  "defaultTermDuration": 12,
  "defaultDurationBasis": "months",
  "defaultInstallmentPlan": "MonthlyPlan",
  "defaultAutoRenewalPlan": "StandardRenewal",
  "defaultDelinquencyPlan": "StandardDelinquency",
  "defaultSearchable": true,
  "enableEntityAnonymization": false,
  "contactRoles": ["Agent", "Broker", "Adjuster"],
  "lossCategories": ["Property", "Liability", "Auto"]
}
```

### Multi-Currency Configuration
```json
{
  "defaultCurrency": "USD",
  "supportedCurrencies": ["USD", "CAD", "EUR", "GBP"],
  "defaultTimeZone": "UTC"
}
```

## Common Timezones

| Timezone | Description |
|----------|-------------|
| `America/New_York` | US Eastern |
| `America/Chicago` | US Central |
| `America/Denver` | US Mountain |
| `America/Los_Angeles` | US Pacific |
| `Europe/London` | UK |
| `UTC` | Universal Time |

## Required Settings

These settings are required in every configuration:
- `defaultCurrency`
- `defaultTimeZone`
- `defaultTermDuration`
- `defaultDurationBasis`
