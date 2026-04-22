# Products Configuration

**Location**: `products/[ProductName]/config.json`

Define insurance products that can be sold.

## Basic Structure

```json
{
  "displayName": "Product Display Name",
  "abstract": false,
  "defaultDurationBasis": "months",
  "defaultInstallmentPlan": "Standard",
  "defaultSearchable": false,
  "defaultTermDuration": 12,
  "numberingTrigger": "creation",
  "eligibleAccountTypes": ["AccountTypeName"],
  "contents": ["RequiredCoverage!", "OptionalCoverage?"],
  "coverageTerms": ["RequiredTerm!", "OptionalTerm?"],
  "charges": ["Premium", "Fee"],
  "documents": ["DocumentName"],
  "data": {
    "field1": {
      "type": "decimal",
      "displayName": "Field 1",
      "min": "1",
      "max": "60"
    }
  },
  "staticData": {
    "productCode": {
      "type": "string",
      "displayName": "Product Code"
    }
  }
}
```

## Optional Properties

```json
{
  "extend": "BaseProductName",
  "defaultAutoRenewalPlan": "AutoRenewalPlanName",
  "defaultDelinquencyPlan": "DelinquencyPlanName",
  "defaultShortfallTolerancePlan": "ShortfallPlanName",
  "numberingPlan": "NumberingPlanName",
  "numberingString": "PROD",
  "withPrecommitReapplication": false
}
```

## Contents Quantifiers

| Suffix | Description | Example |
|--------|-------------|---------|
| ! | Required, auto-created | "BasicCoverage!" |
| ? | Optional | "Collision?" |
| (none) | Required, manual | "Liability" |
| + | One or more required | "Vehicle+" |
| * | Zero or more | "AdditionalInsured*" |

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable product name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `eligibleAccountTypes` | array | Account types that can purchase |
| `contents` | array | Coverages/exposures/policy lines this product has |
| `coverageTerms` | array | Coverage terms available |
| `charges` | array | Charge types for this product |
| `data` | object | Product-level data fields |
| `staticData` | object | Static product data fields |

## Examples

### Simple Product (Direct Coverages)
```json
{
  "displayName": "Travel Insurance",
  "eligibleAccountTypes": ["ConsumerAccount"],
  "contents": ["TripCancellation!", "MedicalEmergency!", "BaggageLoss?"],
  "coverageTerms": ["TravelDeductible!"],
  "charges": ["Premium"],
  "data": {
    "tripDuration": {
      "displayName": "Trip Duration",
      "type": "decimal",
      "min": "1",
      "max": "365"
    }
  },
  "abstract": false
}
```

### Complex Product (With Policy Lines)
```json
{
  "displayName": "Commercial Package",
  "eligibleAccountTypes": ["CommercialAccount"],
  "contents": ["PropertyLine?", "LiabilityLine?"],
  "coverageTerms": ["PolicyDeductible!"],
  "charges": ["Premium", "PolicyFee"],
  "abstract": false
}
```

### Product with Exposures
```json
{
  "displayName": "Auto Insurance",
  "eligibleAccountTypes": ["ConsumerAccount"],
  "contents": ["Vehicle+"],
  "coverageTerms": ["PolicyDeductible!"],
  "charges": ["Premium"],
  "abstract": false
}
```
