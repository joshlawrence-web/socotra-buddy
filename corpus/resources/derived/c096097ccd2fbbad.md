# Invoices API[](https://docs.socotra.com#invoices-api)

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Invoices for a Policy](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoicesForPolicy)[Fetch Invoices for an Account](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoicesForAccount)[Fetch an Invoice with Its Items](https://docs.socotra.com/api/billing/invoicesApi.html#getInvoiceWithItems)[Fetch Invoice Details](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoiceDetails)[Fetch Payments for an Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#fetchPaymentsForAnInvoice)[Fetch Credits for an Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#fetchCreditsForAnInvoice)[Fetch Invoices Targeted By a Payment](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoicesTargetedByAPayment)[Update Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#updateInvoice)[Preview Invoices for Quote](https://docs.socotra.com/api/billing/invoicesApi.html#previewInvoicesForQuote)[Preview Invoices for Transaction](https://docs.socotra.com/api/billing/invoicesApi.html#previewInvoicesForTransaction)[Preview Invoices for Stateless Quote](https://docs.socotra.com/api/billing/invoicesApi.html#previewInvoicesForStatelessQuote)[Fetch Invoice with Number](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoiceWithNumber)[Set Invoice Number](https://docs.socotra.com/api/billing/invoicesApi.html#setInvoiceNumber)[Generate Invoice Number](https://docs.socotra.com/api/billing/invoicesApi.html#generateInvoiceNumber)[Initiate Early Invoicing](https://docs.socotra.com/api/billing/invoicesApi.html#initiateEarlyInvoicing)## Fetch[](https://docs.socotra.com#fetch)

`GET /billing/{tenantLocator}/invoices/quotes/{quoteLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| quoteLocator | path | string | required |
| includeZeroAmountInvoices | query | boolean? | optional |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:invoices Permissions:read,list

`GET /billing/{tenantLocator}/invoices/policies/{policyLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| policyLocator | path | string | required |
| includeZeroAmountInvoices | query | boolean? | optional |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:invoices Permissions:read,list

`GET /billing/{tenantLocator}/invoices/accounts/{accountLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| accountLocator | path | string | required |
| includeZeroAmountInvoices | query | boolean? | optional |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:invoices Permissions:read,list

`GET /billing/{tenantLocator}/invoices/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:invoices Permission:read

requiredlocator stringaccountLocator stringstartTime datetimeendTime datetimedueTime datetimecurrency stringtimezone stringinvoiceState Enum open | settledgeneratedTime datetimeoptionalautopayTime datetime?invoiceNumber string?settledTime datetime?totalAmount number?totalRemainingAmount number?unsettledTime datetime?

requiredlocator stringinvoiceLocator stringtimezone stringamount numberchargeCategory stringchargeType stringinstallmentItemLocators string[]transactionLocators string[]optionalpolicyLocator string?elementStaticLocator string?quoteLocator string?elementType string?remainingAmount number?settlementTime datetime?

`GET /billing/{tenantLocator}/invoices/{locator}/details`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:invoices Permission:read

requiredaccountLocator stringinvoiceLocator stringstartTime datetimeendTime datetimedueTime datetimecurrency stringtimezone stringinvoiceState Enum open | settledgeneratedTime datetimetotalAmount numbertotalRemainingAmount numberoptionalautopayTime datetime?invoiceNumber string?

requiredinvoiceItemLocator stringamount numberchargeCategory stringchargeType stringremainingAmount numberoptionalelementStaticLocator string?elementType string?settlementTime datetime?

requiredelementLocator stringinstallmentItemLocator stringinstallmentLocator stringamount numberoptionaltransactionLocator string?transactionCategory string?transactionEffectiveTime datetime?transactionType string?

requiredamount numberoptionaltransactionCategory string?transactionEffectiveTime datetime?transactionType string?transactionLocator string? (deprecated)

`GET /billing/{tenantLocator}/invoices/{locator}/payments/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| includeReversed | query | boolean? | optional |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:invoices Permissions:read,list

`GET /billing/{tenantLocator}/invoices/{locator}/credits/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| includeReversed | query | boolean? | optional |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:invoices Permissions:read,list

`GET /billing/{tenantLocator}/payments/{locator}/invoices/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| includeReversed | query | boolean? | optional |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:payments Permissions:read,list

requiredlocator stringaccountLocator stringstartTime datetimeendTime datetimedueTime datetimecurrency stringtimezone stringinvoiceState Enum open | settledgeneratedTime datetimetotalAmount numbertotalRemainingAmount numberoptionalautopayTime datetime?invoiceNumber string?settledTime datetime?unsettledTime datetime?

## Update[](https://docs.socotra.com#update)

`PATCH /billing/{tenantLocator}/invoices/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:invoices Permission:write

## Invoice Documents[](https://docs.socotra.com#invoice-documents)

If you have configured invoicing to generate an invoice document, you can fetch it with the [Fetch Invoice Document](https://docs.socotra.com/api/documents/documentsApi.html#fetchInvoiceDocument) endpoint.

## Invoice Preview[](https://docs.socotra.com#invoice-preview)

`GET /billing/{tenantLocator}/invoices/quotes/{locator}/previewInvoices`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| includeZeroAmountInvoices | query | boolean? | optional |
| count | query | int? | optional |

Security Group:invoices Permission:read

`GET /billing/{tenantLocator}/invoices/transactions/{locator}/previewInvoices`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| includeZeroAmountInvoices | query | boolean? | optional |
| count | query | int? | optional |

Security Group:invoices Permission:read

requiredelementStaticLocator stringamount numberchargeCategory stringchargeType stringelementType stringtransactionLocators string[]optionalpolicyLocator string?quoteLocator string?

`GET /billing/{tenantLocator}/invoices/quotes/statelessPreview`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| quotePreviewRequest | query |
|

Security Group:invoices Permission:read

## Numbering[](https://docs.socotra.com#numbering)

`GET /billing/{tenantLocator}/invoices/numbers/{invoiceNumber}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| invoiceNumber | path | string | required |

Security Group:invoices Permission:read

`POST /billing/{tenantLocator}/invoices/{locator}/number/set`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| invoiceNumber | query | string | required |

Security Group:invoices Permission:write

`POST /billing/{tenantLocator}/invoices/{locator}/number/generate`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:invoices Permission:write

## Early Invoicing[](https://docs.socotra.com#early-invoicing)

`POST /billing/{tenantLocator}/invoices/earlyInvoicing`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |

Security Group:invoices Permission:write

requiredignoreHolds booleaninstallmentLocators string[]optionalaccountLocator string?timezone string?invoiceDueTime datetime?invoiceThroughTime datetime?
