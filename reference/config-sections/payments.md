# Payments Configuration

**Location**: `payments/[PaymentName]/config.json`

Define payment types and processing configurations.

## Basic Structure

```json
{
  "displayName": "Payment Display Name",
  "abstract": false,
  "defaultSearchable": false,
  "numberingPlan": "DefaultNumberingPlan",
  "data": {
    "paymentMethod": {
      "type": "string",
      "displayName": "Payment Method",
      "options": ["Check", "ACH", "Credit Card", "Wire"]
    },
    "paymentDate": {
      "type": "date",
      "displayName": "Payment Date"
    }
  }
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable payment name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `defaultSearchable` | boolean | Default searchability |
| `numberingPlan` | string | Numbering plan for payment numbers |
| `data` | object | Payment-specific data fields |
| `extend` | string | Inherit from another payment type |

## Usage

- Defines incoming payment structures
- Supports various payment methods
- Used for premium collection and processing

## Examples

### Standard Payment
```json
{
  "displayName": "Standard Payment",
  "abstract": false,
  "data": {
    "paymentMethod": {
      "type": "string",
      "displayName": "Payment Method",
      "options": ["Check", "ACH", "Credit Card", "Wire"]
    },
    "amount": {
      "type": "decimal",
      "displayName": "Amount",
      "min": "0"
    },
    "paymentDate": {
      "type": "date",
      "displayName": "Payment Date"
    },
    "referenceNumber": {
      "type": "string?",
      "displayName": "Reference Number",
      "maxLength": 50
    }
  }
}
```

### Credit Card Payment
```json
{
  "displayName": "Credit Card Payment",
  "abstract": false,
  "data": {
    "cardType": {
      "type": "string",
      "displayName": "Card Type",
      "options": ["Visa", "Mastercard", "Amex", "Discover"]
    },
    "lastFourDigits": {
      "type": "string",
      "displayName": "Last 4 Digits",
      "maxLength": 4
    },
    "authorizationCode": {
      "type": "string?",
      "displayName": "Authorization Code",
      "maxLength": 20
    }
  }
}
```

### ACH Payment
```json
{
  "displayName": "ACH Payment",
  "abstract": false,
  "data": {
    "bankName": {
      "type": "string?",
      "displayName": "Bank Name",
      "maxLength": 100
    },
    "accountType": {
      "type": "string",
      "displayName": "Account Type",
      "options": ["Checking", "Savings"]
    },
    "lastFourDigits": {
      "type": "string",
      "displayName": "Last 4 Digits",
      "maxLength": 4
    }
  }
}
```

### Refund Payment
```json
{
  "displayName": "Refund",
  "abstract": false,
  "data": {
    "refundMethod": {
      "type": "string",
      "displayName": "Refund Method",
      "options": ["Original Method", "Check", "ACH"]
    },
    "refundReason": {
      "type": "string",
      "displayName": "Refund Reason",
      "maxLength": 500
    }
  }
}
```
