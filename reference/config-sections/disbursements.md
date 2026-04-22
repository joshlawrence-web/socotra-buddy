# Disbursements Configuration

**Location**: `disbursements/[DisbursementName]/config.json`

Define outgoing payment configurations.

## Basic Structure

```json
{
  "displayName": "Disbursement Display Name",
  "abstract": false,
  "defaultSearchable": false,
  "numberingPlan": "DefaultNumberingPlan",
  "data": {
    "disbursementType": {
      "type": "string",
      "displayName": "Disbursement Type",
      "options": ["Refund", "Claim Payment", "Commission"]
    }
  }
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable disbursement name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `defaultSearchable` | boolean | Default searchability |
| `numberingPlan` | string | Numbering plan for disbursement numbers |
| `data` | object | Disbursement-specific data fields |
| `extend` | string | Inherit from another disbursement type |

## Usage

- Defines outgoing payment structures
- Used for refunds, claim payments, commissions
- Tracks payment method and status

## Examples

### Refund Disbursement
```json
{
  "displayName": "Premium Refund",
  "abstract": false,
  "data": {
    "refundMethod": {
      "type": "string",
      "displayName": "Refund Method",
      "options": ["Check", "ACH", "Original Payment Method"]
    },
    "refundReason": {
      "type": "string",
      "displayName": "Refund Reason",
      "options": ["Cancellation", "Overpayment", "Adjustment"]
    }
  }
}
```

### Claim Payment
```json
{
  "displayName": "Claim Payment",
  "abstract": false,
  "data": {
    "paymentType": {
      "type": "string",
      "displayName": "Payment Type",
      "options": ["Indemnity", "Expense", "Subrogation Recovery"]
    },
    "payeeName": {
      "type": "string",
      "displayName": "Payee Name",
      "maxLength": 100
    },
    "payeeType": {
      "type": "string",
      "displayName": "Payee Type",
      "options": ["Insured", "Claimant", "Vendor", "Attorney"]
    }
  }
}
```

### Commission Payment
```json
{
  "displayName": "Commission Payment",
  "abstract": false,
  "data": {
    "agentId": {
      "type": "string",
      "displayName": "Agent ID",
      "maxLength": 50
    },
    "commissionType": {
      "type": "string",
      "displayName": "Commission Type",
      "options": ["New Business", "Renewal", "Bonus"]
    },
    "commissionRate": {
      "type": "decimal",
      "displayName": "Commission Rate",
      "min": "0",
      "max": "100"
    }
  }
}
```

### Vendor Payment
```json
{
  "displayName": "Vendor Payment",
  "abstract": false,
  "data": {
    "vendorId": {
      "type": "string",
      "displayName": "Vendor ID",
      "maxLength": 50
    },
    "vendorName": {
      "type": "string",
      "displayName": "Vendor Name",
      "maxLength": 100
    },
    "invoiceNumber": {
      "type": "string?",
      "displayName": "Invoice Number",
      "maxLength": 50
    }
  }
}
```
