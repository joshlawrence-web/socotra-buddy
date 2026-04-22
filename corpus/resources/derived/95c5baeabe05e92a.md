# Billing Holds API[](https://docs.socotra.com#billing-holds-api)

Billing Holds are used to temporarily suspend invoicing and delinquency processes including lapse.

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch All Holds for an Account](https://docs.socotra.com/api/billing/holdsApi.html#fetchAllHoldsForAnAccount)[Create Hold](https://docs.socotra.com/api/billing/holdsApi.html#createHold)[Update Hold](https://docs.socotra.com/api/billing/holdsApi.html#updateHold)[Validate Hold](https://docs.socotra.com/api/billing/holdsApi.html#validateHold)[Activate Hold](https://docs.socotra.com/api/billing/holdsApi.html#activateHold)[Release Hold](https://docs.socotra.com/api/billing/holdsApi.html#releaseHold)[Reset Hold](https://docs.socotra.com/api/billing/holdsApi.html#resetHold)[Discard Hold](https://docs.socotra.com/api/billing/holdsApi.html#discardHold)## Fetch[](https://docs.socotra.com#fetch)

requiredlocator stringaccountLocator stringholdState Enum draft | validated | active | discarded | releasedtargetType Enum invoicing | delinquencyupdatedAt datetimecreatedAt datetimeoptional

`GET /billing/{tenantLocator}/holds/accounts/{accountLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| accountLocator | path | string | required |
| state | query | Enum? draft | validated | active | discarded | released | optional |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:holds Permissions:read,list

## Creation and Update[](https://docs.socotra.com#creation-and-update)

`PATCH /billing/{tenantLocator}/holds/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:holds Permission:write

## Execution[](https://docs.socotra.com#execution)

`PATCH /billing/{tenantLocator}/holds/{locator}/validate`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:holds Permission:write

`PATCH /billing/{tenantLocator}/holds/{locator}/activate`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:holds Permission:write

## Release, Reset, and Discard[](https://docs.socotra.com#release-reset-and-discard)

`PATCH /billing/{tenantLocator}/holds/{locator}/release`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:holds Permission:write

`PATCH /billing/{tenantLocator}/holds/{locator}/reset`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:holds Permission:write

`PATCH /billing/{tenantLocator}/holds/{locator}/discard`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:holds Permission:write
