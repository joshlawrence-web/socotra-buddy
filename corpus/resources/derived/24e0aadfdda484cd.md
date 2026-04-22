# Payments API[](https://docs.socotra.com#payments-api)

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Multiple Payments](https://docs.socotra.com/api/billing/paymentsApi.html#fetchMultiplePayments)[Fetch Subpayments](https://docs.socotra.com/api/billing/paymentsApi.html#fetchSubpayments)[Fetch Payments with Number](https://docs.socotra.com/api/billing/paymentsApi.html#fetchPaymentsWithNumber)[Create a Payment](https://docs.socotra.com/api/billing/paymentsApi.html#createPayment)[Update a Payment](https://docs.socotra.com/api/billing/paymentsApi.html#updatePayment)[Update a Payment (overwrite extension data)](https://docs.socotra.com/api/billing/paymentsApi.html#updatePaymentOverwriteData)[Validate a Payment](https://docs.socotra.com/api/billing/paymentsApi.html#validatePayment)[Post a Payment](https://docs.socotra.com/api/billing/paymentsApi.html#postPayment)[Reverse a Posted Payment](https://docs.socotra.com/api/billing/paymentsApi.html#reversePayment)[Reset a Validated Payment Back to Draft State](https://docs.socotra.com/api/billing/paymentsApi.html#resetPayment)[Discard a Payment](https://docs.socotra.com/api/billing/paymentsApi.html#discardPayment)[Set Payment Number](https://docs.socotra.com/api/billing/paymentsApi.html#setPaymentNumber)[Generate Payment Number](https://docs.socotra.com/api/billing/paymentsApi.html#generatePaymentNumber)[Execute Payment](https://docs.socotra.com/api/billing/paymentsApi.html#executePayment)[Cancel Payment](https://docs.socotra.com/api/billing/paymentsApi.html#cancelPayment)[Fail Payment](https://docs.socotra.com/api/billing/paymentsApi.html#failPayment)[Fetch shortfall credits](https://docs.socotra.com/api/billing/paymentsApi.html#listShortfallCredits)## Fetch[](https://docs.socotra.com#fetch)

`GET /billing/{tenantLocator}/payments/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:read

`GET /billing/{tenantLocator}/payments/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| offset | query | int? | optional |
| count | query | int? | optional |
| accountLocator | query | string? | optional |
| targetContainerLocator | query | string? | optional |
| extended | query | boolean? | optional |

Security Group:payments Permissions:read,list

`GET /billing/{tenantLocator}/payments/{locator}/subpayments/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |

Security Group:payments Permissions:read,list

`GET /billing/{tenantLocator}/payments/numbers/{paymentNumber}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| paymentNumber | path | string | required |

Security Group:payments Permissions:read,list

requiredlocator stringcurrency stringpaymentState Enum cancelled | discarded | draft | executing | failed | posted | requested | reversed | validatedamount numbertype stringcreatedAt datetimecreatedBy uuidshortfallCreditLocators string[]optionalaccountLocator string?aggregatePaymentLocator string?externalCashTransactionLocator string?retryPlanName string?anonymizedAt datetime?nextRequestTime datetime?paymentMode Enum? aggregate | normalpaymentNumber string?postedAt datetime?remainingAmount number?reversalReason string?reversedAt datetime?reversedBy uuid?data map<string,object>?

requiredcontainerLocator stringcontainerType Enum account | invoice | invoiceItem | subpaymentoptionalamount number?

requiredpaymentRequestLocator stringpaymentRequestState Enum completed | error | failed | pendingdata map<string,object>optionalnote string?requestTime datetime?transactionId string?

## Create and Update[](https://docs.socotra.com#create-and-update)

`POST /billing/{tenantLocator}/payments`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |

Security Group:payments Permission:write

requiredamount numbertype stringdata map<string,object>optionalaccountLocator string?financialInstrumentLocator string?retryPlanName string?currency string?paymentMode Enum? aggregate | normaltransactionMethod Enum? ach | cash | eft | standard | wiretransactionNumber string?useDefaultFinancialInstrument boolean?

`PATCH /billing/{tenantLocator}/payments/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

requiredremoveData map<string,object>removeTargets string[]setData map<string,object>optionalaccountLocator string?financialInstrumentLocator string?retryPlanName string?currency string?amount number?nextRequestTime datetime?paymentMode Enum? aggregate | normaltransactionMethod Enum? ach | cash | eft | standard | wiretransactionNumber string?type string?useDefaultFinancialInstrument boolean?

`PUT /billing/{tenantLocator}/payments/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`PATCH /billing/{tenantLocator}/payments/{locator}/validate`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`PATCH /billing/{tenantLocator}/payments/{locator}/post`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`PATCH /billing/{tenantLocator}/payments/{locator}/reverse`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`PATCH /billing/{tenantLocator}/payments/{locator}/reset`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`PATCH /billing/{tenantLocator}/payments/{locator}/discard`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`POST /billing/{tenantLocator}/payments/{locator}/number/set`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| paymentNumber | query | string | required |

Security Group:payments Permission:write

`POST /billing/{tenantLocator}/payments/{locator}/number/generate`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

## Payment Requests[](https://docs.socotra.com#payment-requests)

`PATCH /billing/{tenantLocator}/payments/{locator}/request`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`PATCH /billing/{tenantLocator}/payments/{locator}/cancel`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

`PATCH /billing/{tenantLocator}/payments/{locator}/fail`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:payments Permission:write

## Shortfall Credits[](https://docs.socotra.com#shortfall-credits)

`GET /billing/{tenantLocator}/payments/{locator}/shortfallCredits/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |

Security Group:payments Permissions:read,list

requiredlocator stringaccountLocator stringparentCreditLocator stringcurrency stringshortfallCreditState Enum draft | distributed | reversedamount numbercreditType Enum creditDistribution | disbursement | payment | shortfallWriteOff | subpayment | writeOffcreatedAt datetimecreatedBy uuidoptionalreversalReason string?

## Payments by invoice[](https://docs.socotra.com#payments-by-invoice)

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
