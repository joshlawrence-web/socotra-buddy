# Tables Configuration

**Location**: `tables/[TableName]/config.json`

Define lookup tables for rating and other purposes.

## Basic Structure

```json
{
  "selectionTimeBasis": "termStartTime",
  "columns": {
    "territory": {
      "dataType": "string",
      "isKey": true
    },
    "buildingType": {
      "dataType": "string",
      "isKey": true
    },
    "rateFactor": {
      "dataType": "decimal",
      "isKey": false
    }
  }
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `selectionTimeBasis` | string | When to evaluate the table |
| `columns` | object | Column definitions |

## Column Properties

| Property | Type | Description |
|----------|------|-------------|
| `dataType` | string | Data type (string/decimal/integer/boolean) |
| `isKey` | boolean | Whether column is used for lookups |

## Column Types

- **Key columns** (`isKey: true`) - Used for lookups and filtering
- **Value columns** (`isKey: false`) - Returned values from table lookups

## Selection Time Basis Options

| Value | Description |
|-------|-------------|
| `termStartTime` | Evaluate at term start |
| `transactionTime` | Evaluate at transaction time |
| `policyStartTime` | Evaluate at policy start |
| `currentTime` | Evaluate at current time |

## Data Types

| Type | Description |
|------|-------------|
| `string` | Text values |
| `decimal` | Numeric values (use for ALL numbers) |
| `boolean` | True/false |

**Note:** Always use `decimal` for numeric columns, not `integer`.

## Usage

- Used by rating plugins for lookups
- CSV data stored in bootstrap
- Reference in plugins: `getTable(TableName.class)`

## Examples

### Rate Factor Table
```json
{
  "selectionTimeBasis": "termStartTime",
  "columns": {
    "territory": { "dataType": "string", "isKey": true },
    "vehicleType": { "dataType": "string", "isKey": true },
    "baseFactor": { "dataType": "decimal", "isKey": false },
    "surcharge": { "dataType": "decimal", "isKey": false }
  }
}
```

### Territory Table
```json
{
  "selectionTimeBasis": "termStartTime",
  "columns": {
    "zipCode": { "dataType": "string", "isKey": true },
    "territory": { "dataType": "string", "isKey": false },
    "riskScore": { "dataType": "decimal", "isKey": false }
  }
}
```

### Multi-Key Lookup Table
```json
{
  "selectionTimeBasis": "termStartTime",
  "columns": {
    "state": { "dataType": "string", "isKey": true },
    "coverageType": { "dataType": "string", "isKey": true },
    "ageGroup": { "dataType": "string", "isKey": true },
    "rate": { "dataType": "decimal", "isKey": false },
    "minPremium": { "dataType": "decimal", "isKey": false }
  }
}
```

## Plugin Usage

```java
// Get table selector
var selector = ResourceSelectorFactory.getInstance()
    .getSelector(request.quote());

// Lookup record
var record = selector
    .getTable(RateFactors.class)
    .getRecord(RateFactors.makeKey(territory, vehicleType));

if (record.isPresent()) {
    BigDecimal factor = record.get().baseFactor();
}
```

## CSV Data Format

Table data is stored in CSV files. Column headers must match the column names defined in config.json:

```csv
territory,vehicleType,baseFactor,surcharge
URBAN,Sedan,1.25,0.05
URBAN,SUV,1.35,0.08
RURAL,Sedan,0.95,0.02
RURAL,SUV,1.05,0.04
```

## Bootstrap Deployment

Table CSV data can be deployed automatically during tenant creation using the bootstrap directory.

Place CSV files in `bootstrap/resources/resourceFiles/tables/` and configure in `bootstrap/resources/config.json`.

See: `./bootstrap.md` for full bootstrap configuration details
