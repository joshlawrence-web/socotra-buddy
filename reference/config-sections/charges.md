# Charges Configuration

**Location**: `charges/[ChargeName]/config.json`

Define charge types for premiums, fees, taxes, and other financial tracking.

## Overview

Charges are objects that record financial amounts on quotes and policy transactions. Each charge has:

- An **amount** (e.g., $42.50)
- A **rate** (amount per unit time)
- An optional **referenceRate** (for advanced pricing)
- A **category** (built-in, e.g., premium or tax)
- A **type** (configured per tenant, e.g., stampTax, goodDriverDiscount)
- A **tag** (short note added via rating plugin)

For each quote or policy transaction element, at most one charge of a given type is allowed.

During installment scheduling, each charge is split into installment items based on the installment plan and billing settings.

## Basic Structure

```json
{
  "category": "premium",
  "handling": "normal",
  "invoicing": "scheduled",
  "transactionBundlingEnabled": false
}
```

## Properties Reference

| Property | Type | Description |
|----------|------|-------------|
| `category` | string | Built-in charge category (see below) |
| `handling` | string | How charge is processed |
| `invoicing` | string | When charge is invoiced |
| `transactionBundlingEnabled` | boolean | Enable transaction bundling |

## Categories

Categories are **built-in and not extendable**. All charge types must use one of these:

| Category | Description |
|----------|-------------|
| `premium` | Insurance premiums |
| `tax` | Tax charges |
| `fee` | Administrative fees |
| `surcharge` | Additional charges |
| `credit` | Credit amounts |
| `nonfinancial` | Tracked but not invoiced |

### Nonfinancial Charges

Charges with category `nonfinancial` will **not** be processed for presentation on invoices.

Use cases for nonfinancial charges:
- **Commissions** - Track agent/broker commissions without invoicing customers
- **Technical premium** - Record actuarial premium for reporting
- **Internal tracking** - Any financial info not paid by insureds or to agents

## Handling Options

| Handling | Description |
|----------|-------------|
| `normal` | Standard charge processing |
| `flat` | Flat-rate processing |

## Invoicing Options

| Invoicing | Description |
|-----------|-------------|
| `immediate` | Invoice immediately |
| `next` | Invoice in next cycle |
| `scheduled` | Invoice on schedule |

## Charge Types vs Categories

- **Categories** are built-in (premium, tax, fee, surcharge, credit, nonfinancial)
- **Types** are configured per tenant (e.g., stampTax, goodDriverDiscount)
- Each type specifies a category in tenant configuration
- During pricing, the rating plugin returns the **type** (category is inferred)

## Examples

### Premium Charge
```json
{
  "category": "premium",
  "handling": "normal",
  "invoicing": "scheduled",
  "transactionBundlingEnabled": false
}
```

### Tax Charge
```json
{
  "category": "tax",
  "handling": "normal",
  "invoicing": "scheduled",
  "transactionBundlingEnabled": false
}
```

### Fee Charge
```json
{
  "category": "fee",
  "handling": "flat",
  "invoicing": "immediate",
  "transactionBundlingEnabled": false
}
```

### Commission (Nonfinancial)
```json
{
  "category": "nonfinancial",
  "handling": "normal",
  "invoicing": "scheduled",
  "transactionBundlingEnabled": false
}
```

### Credit Charge
```json
{
  "category": "credit",
  "handling": "normal",
  "invoicing": "scheduled",
  "transactionBundlingEnabled": false
}
```

## Reference Rates

Reference rates are used for advanced pricing processes and are generally not needed for most cases.

Reference rates allow you to record a canonical rate independently of the actual rate used in price calculation. They say: "when I want to know the 'real' rate for the charge, use this reference value, but I may manipulate the actual rate to coerce a desired amount."

**Example:** To round charges to whole dollars for a policy charging $100/month over 5.085 months:
- Normal calculation: $508.50
- Set `referenceRate` to 100 and `rate` to 99.9017 → $508.00
- Or set `referenceRate` to 100 and `amount` to $508.00, system computes rate

Tracking two different rates ensures you can reliably detect rate changes during policy transactions.

> **Note:** Avoid reference rates unless essential. If you don't need them, ignore them.

## Data Precision

Prices (amount values) are stored with precision based on currency. Most currencies use two digits of precision.

## Rating Plugin Usage

```java
RatingItem.builder()
    .elementLocator(coverage.locator())
    .chargeType(ChargeType.premium)  // Matches charge type
    .rate(calculatedAmount)
    .build();
```

## Common Charge Configurations

| Name | Category | Typical Use |
|------|----------|-------------|
| Premium | premium | Base insurance premium |
| Tax | tax | Insurance taxes |
| SSNContribution | tax | Italian SSN contribution |
| PolicyFee | fee | Policy issuance fee |
| InvoiceFee | fee | Per-invoice processing fee |
| Surcharge | surcharge | Risk surcharges |
| Commission | nonfinancial | Agent/broker commission (not invoiced) |
| TechnicalPremium | nonfinancial | Actuarial premium for reporting |
