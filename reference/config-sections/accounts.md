# Accounts Configuration

**Location**: `accounts/[AccountName]/config.json`

Define account types that can hold policies.

## Basic Structure

```json
{
  "displayName": "Account Display Name",
  "abstract": false,
  "data": {
    "firstName": {
      "displayName": "First Name",
      "type": "string",
      "maxLength": 50
    },
    "lastName": {
      "displayName": "Last Name",
      "type": "string",
      "maxLength": 50
    },
    "email": {
      "displayName": "Email Address",
      "type": "string",
      "maxLength": 100,
      "regex": "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$"
    }
  }
}
```

## Optional Properties

```json
{
  "extend": "BaseAccountName",
  "defaultInvoiceDocument": "DefaultInvoice",
  "defaultSearchable": false,
  "invoiceNumberingPlan": "InvoiceNumberingPlan",
  "numberingPlan": "AccountNumberingPlan",
  "numberingTrigger": "creation",
  "searchableFieldsDepth": 2,
  "contacts": {
    "agent": ["Agent"],
    "broker": ["Broker"]
  }
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `displayName` | string | Human-readable account type name |
| `abstract` | boolean | Base template (true) or concrete (false) |
| `data` | object | Account-specific data fields |
| `extend` | string | Inherit from another account type |
| `defaultInvoiceDocument` | string | Default document for invoices |
| `defaultSearchable` | boolean | Default searchability setting |
| `numberingPlan` | string | Plan for generating account numbers |
| `numberingTrigger` | string | When to generate number (creation/validation) |
| `contacts` | object | Contact roles and their allowed types |

## Data Field Types

- `string` - Text values
- `decimal` - Numeric values (NOT integer!)
- `boolean` - True/false values
- `date` - Date values

## Examples

### Consumer Account
```json
{
  "displayName": "Consumer Account",
  "data": {
    "firstName": { "type": "string", "displayName": "First Name", "maxLength": 100 },
    "lastName": { "type": "string", "displayName": "Last Name", "maxLength": 100 },
    "dateOfBirth": { "type": "date", "displayName": "Date of Birth" }
  },
  "abstract": false
}
```

### Commercial Account
```json
{
  "displayName": "Commercial Account",
  "data": {
    "companyName": { "type": "string", "displayName": "Company Name", "maxLength": 200 },
    "taxId": { "type": "string", "displayName": "Tax ID", "maxLength": 20 },
    "companyType": {
      "type": "string",
      "displayName": "Company Type",
      "options": ["Corporation", "LLC", "Partnership", "Sole Proprietorship"]
    }
  },
  "abstract": false
}
```
