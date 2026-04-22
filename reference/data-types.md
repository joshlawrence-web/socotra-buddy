# Data Types Reference

Complete reference for data field types in Socotra configurations.

## Available Data Types

| Type | Description | Use Case |
|------|-------------|----------|
| `string` | Text values | Names, descriptions, codes |
| `decimal` | Numeric values | Amounts, rates, counts |
| `boolean` | True/false | Flags, yes/no fields |
| `date` | Date values | Dates without time |
| `timestamp` | Date with time | Date and time values |

## CRITICAL: Use `decimal` for Numbers

**ALWAYS use `decimal` for numeric fields. NEVER use `integer`.**

```json
// CORRECT
"vehicleYear": { "type": "decimal", "min": "1900", "max": "2030" }

// WRONG - Will cause validation error
"vehicleYear": { "type": "integer", "min": "1900", "max": "2030" }
```

## String Type

```json
{
  "fieldName": {
    "type": "string",
    "displayName": "Field Name",
    "minLength": 1,
    "maxLength": 100,
    "regex": "^[A-Z0-9]+$"
  }
}
```

### String Constraints

| Constraint | Type | Description |
|------------|------|-------------|
| `minLength` | number | Minimum string length |
| `maxLength` | number | Maximum string length |
| `regex` | string | Regular expression pattern |
| `options` | array | Allowed values (dropdown) |

### String with Options
```json
{
  "vehicleType": {
    "type": "string",
    "displayName": "Vehicle Type",
    "options": ["Sedan", "SUV", "Truck", "Van", "Motorcycle"]
  }
}
```

## Decimal Type

```json
{
  "fieldName": {
    "type": "decimal",
    "displayName": "Field Name",
    "min": "0",
    "max": "1000000",
    "precision": 2
  }
}
```

### Decimal Constraints

| Constraint | Type | Description |
|------------|------|-------------|
| `min` | string | Minimum value (as string) |
| `max` | string | Maximum value (as string) |
| `precision` | number | Decimal places |
| `roundingMode` | string | Rounding mode when rounding is invoked. Valid values: `ceiling`, `down`, `floor`, `halfDown`, `halfEven`, `halfUp`, `up` |

**Important:** min and max must be strings, not numbers.

```json
// CORRECT
"min": "0",
"max": "100000"

// WRONG
"min": 0,
"max": 100000
```

## Boolean Type

```json
{
  "isCommercialUse": {
    "type": "boolean",
    "displayName": "Commercial Use"
  }
}
```

No additional constraints for boolean.

## Date Type

```json
{
  "effectiveDate": {
    "type": "date",
    "displayName": "Effective Date",
    "min": "2020-01-01",
    "max": "2030-12-31"
  }
}
```

### Date Constraints

| Constraint | Type | Description |
|------------|------|-------------|
| `min` | string | Minimum date (ISO format) |
| `max` | string | Maximum date (ISO format) |

## Timestamp Type

```json
{
  "submissionTime": {
    "type": "timestamp",
    "displayName": "Submission Time"
  }
}
```

## Optional Fields

Add ? suffix to type for optional fields:

```json
{
  "middleName": {
    "type": "string?",
    "displayName": "Middle Name",
    "maxLength": 50
  },
  "additionalNotes": {
    "type": "string?",
    "displayName": "Additional Notes",
    "maxLength": 500
  }
}
```

## Scope

`scope` is an optional property that applies to any field type. It controls which quoting/policy stages the field is associated with.

| Value | Description |
|-------|-------------|
| `QQ` | Quick Quotes |
| `Q` | Quotes |
| `P` | Policies |

Multiple scopes can be combined as a comma-separated string:

```json
{
  "vehicleType": {
    "type": "string",
    "displayName": "Vehicle Type",
    "scope": "Q, P"
  },
  "quickQuoteEstimate": {
    "type": "decimal",
    "displayName": "Estimated Premium",
    "scope": "QQ"
  }
}
```

## Tag

`tag` is an optional property that applies to any field type. It is an array of metadata strings consumed by the UI during rendering.

| Common Tag | Description |
|------------|-------------|
| `hidden` | Field is not shown in the UI |
| `readOnly` | Field is displayed but not editable |
| `multiselect` | Renders options as a multi-select input. Requires an array type (e.g. `string*`, `string+`) and an `options` array. |
| `currency.{CURRENCY_CODE}` | Formats the field as a currency. `CURRENCY_CODE` is the ISO 4217 three-letter code (e.g. `currency.USD`, `currency.EUR`, `currency.JPY`) |
| `radio-group` | Renders options as radio buttons instead of a dropdown. Requires `type: string` and an `options` array. Best for small, fixed sets of choices. |

```json
{
  "internalNotes": {
    "type": "string",
    "displayName": "Internal Notes",
    "tag": ["hidden"]
  },
  "policyNumber": {
    "type": "string",
    "displayName": "Policy Number",
    "tag": ["readOnly"]
  },
  "premiumAmount": {
    "type": "decimal",
    "displayName": "Premium Amount",
    "tag": ["currency.USD"]
  },
  "coverageAddOns": {
    "type": "string*",
    "displayName": "Coverage Add-ons",
    "tag": ["multiselect"],
    "options": [
      "Roadside Assistance",
      "Rental Reimbursement",
      "Towing and Labor",
      "Glass Coverage"
    ]
  },
  "paymentFrequency": {
    "type": "string",
    "displayName": "Payment Frequency",
    "tag": ["radio-group"],
    "options": ["Monthly", "Quarterly", "Annually"]
  }
}
```

## Default Values

`defaultValue` applies to all field types. The value is used if a required field is absent upon validation.

```json
{
  "vehicleType": {
    "type": "string",
    "displayName": "Vehicle Type",
    "options": ["Sedan", "SUV", "Truck"],
    "defaultValue": "Sedan"
  },
  "coverageLimit": {
    "type": "decimal",
    "displayName": "Coverage Limit",
    "defaultValue": "100000"
  },
  "isCommercialUse": {
    "type": "boolean",
    "displayName": "Commercial Use",
    "defaultValue": "false"
  },
  "effectiveDate": {
    "type": "date",
    "displayName": "Effective Date",
    "defaultValue": "2024-01-01"
  }
}
```

## Complete Examples

### Personal Information
```json
{
  "firstName": {
    "type": "string",
    "displayName": "First Name",
    "minLength": 1,
    "maxLength": 50
  },
  "lastName": {
    "type": "string",
    "displayName": "Last Name",
    "minLength": 1,
    "maxLength": 50
  },
  "middleName": {
    "type": "string?",
    "displayName": "Middle Name",
    "maxLength": 50
  },
  "dateOfBirth": {
    "type": "date",
    "displayName": "Date of Birth"
  },
  "email": {
    "type": "string",
    "displayName": "Email",
    "maxLength": 100,
    "regex": "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$"
  }
}
```

### Vehicle Information
```json
{
  "vin": {
    "type": "string",
    "displayName": "VIN",
    "minLength": 17,
    "maxLength": 17
  },
  "vehicleYear": {
    "type": "decimal",
    "displayName": "Year",
    "min": "1900",
    "max": "2030"
  },
  "vehicleMake": {
    "type": "string",
    "displayName": "Make",
    "maxLength": 50
  },
  "vehicleModel": {
    "type": "string",
    "displayName": "Model",
    "maxLength": 50
  },
  "vehicleValue": {
    "type": "decimal",
    "displayName": "Value",
    "min": "0",
    "max": "1000000",
    "precision": 2
  },
  "vehicleType": {
    "type": "string",
    "displayName": "Type",
    "options": ["Sedan", "SUV", "Truck", "Van"]
  }
}
```

### Property Information
```json
{
  "propertyValue": {
    "type": "decimal",
    "displayName": "Property Value",
    "min": "0",
    "max": "100000000",
    "precision": 2
  },
  "yearBuilt": {
    "type": "decimal",
    "displayName": "Year Built",
    "min": "1800",
    "max": "2030"
  },
  "squareFootage": {
    "type": "decimal",
    "displayName": "Square Footage",
    "min": "0"
  },
  "constructionType": {
    "type": "string",
    "displayName": "Construction Type",
    "options": ["Frame", "Masonry", "Steel", "Concrete"]
  },
  "sprinklered": {
    "type": "boolean",
    "displayName": "Sprinklered"
  }
}
```

## Common Validation Errors

### "type [Integer] is not defined"
**Solution:** Change `type: "integer"` to `type: "decimal"`

### "min cannot be specified for non-numeric type"
**Solution:** Ensure type is `decimal` and min/max are strings

### "regex pattern is invalid"
**Solution:** Escape special characters properly in regex
