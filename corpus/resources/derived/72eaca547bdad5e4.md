# Disbursements API[](https://docs.socotra.com#disbursements-api)

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Multiple Disbursements](https://docs.socotra.com/api/billing/disbursementsApi.html#fetchMultipleDisbursements)[Create a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#createDisbursement)[Update a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#updateDisbursement)[Update a Disbursement and Replace Extension Data](https://docs.socotra.com/api/billing/disbursementsApi.html#updateDisbursementReplaceData)[Validate a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#validateDisbursement)[Approve a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#approveDisbursement)[Execute a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#executeDisbursement)[Reject a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#rejectDisbursement)[Reset a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#resetDisbursement)[Reverse a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#reverseDisbursement)[Discard a Disbursement](https://docs.socotra.com/api/billing/disbursementsApi.html#discardDisbursement)[Fetch Disbursements with Number](https://docs.socotra.com/api/billing/disbursementsApi.html#fetchDisbursementsWithNumber)[Set Disbursement Number](https://docs.socotra.com/api/billing/disbursementsApi.html#setDisbursementNumber)[Generate Disbursement Number](https://docs.socotra.com/api/billing/disbursementsApi.html#generateDisbursementNumber)## Fetch[](https://docs.socotra.com#fetch)

`GET /billing/{tenantLocator}/disbursements/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:read

`GET /billing/{tenantLocator}/disbursements/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| offset | query | int? | optional |
| count | query | int? | optional |
| accountLocator | query | string? | optional |
| extended | query | boolean? | optional |

Security Group:disbursements Permissions:read,list

requiredlocator stringcurrency stringdisbursementState Enum draft | validated | approved | executed | reversed | rejected | discardedamount numbertype stringdata map<string,object>createdAt datetimecreatedBy uuidoptionalaccountLocator string?externalCashTransactionLocator string?anonymizedAt datetime?disbursementNumber string?

## Lifecycle[](https://docs.socotra.com#lifecycle)

`POST /billing/{tenantLocator}/disbursements`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |

Security Group:disbursements Permission:write

requiredamount numbertype stringuseDefaultFinancialInstrument booleandata map<string,object>optionalaccountLocator string?financialInstrumentLocator string?currency string?transactionMethod Enum? ach | cash | eft | standard | wiretransactionNumber string?

`PATCH /billing/{tenantLocator}/disbursements/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

requiredremoveData map<string,object>removeSources string[]setData map<string,object>optionalaccountLocator string?financialInstrumentLocator string?currency string?amount number?transactionMethod Enum? ach | cash | eft | standard | wiretransactionNumber string?type string?useDefaultFinancialInstrument boolean?

Updates the disbursement and replaces all existing data extensions with the data.

`PUT /billing/{tenantLocator}/disbursements/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

requiredamount numbertype stringuseDefaultFinancialInstrument booleandata map<string,object>optionalaccountLocator string?financialInstrumentLocator string?currency string?transactionMethod Enum? ach | cash | eft | standard | wiretransactionNumber string?

`PATCH /billing/{tenantLocator}/disbursements/{locator}/validate`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

`PATCH /billing/{tenantLocator}/disbursements/{locator}/approve`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

`PATCH /billing/{tenantLocator}/disbursements/{locator}/execute`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

`PATCH /billing/{tenantLocator}/disbursements/{locator}/reject`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

`PATCH /billing/{tenantLocator}/disbursements/{locator}/reset`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

`PATCH /billing/{tenantLocator}/disbursements/{locator}/reverse`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

`PATCH /billing/{tenantLocator}/disbursements/{locator}/discard`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write

## Numbering[](https://docs.socotra.com#numbering)

`GET /billing/{tenantLocator}/disbursements/numbers/{disbursementNumber}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| disbursementNumber | path | string | required |

Security Group:disbursements Permissions:read,list

`POST /billing/{tenantLocator}/disbursements/{locator}/number/set`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| disbursementNumber | query | string | required |

Security Group:disbursements Permission:write

`POST /billing/{tenantLocator}/disbursements/{locator}/number/generate`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:disbursements Permission:write
