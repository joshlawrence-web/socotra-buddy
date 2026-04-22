# Policy Transactions Schedules API[](https://docs.socotra.com#policy-transactions-schedules-api)

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Get a Schedule and items](https://docs.socotra.com/api/policyManagement/policyTransactionsSchedulesApi.html#getTransactionSchedule)[Add items to schedule](https://docs.socotra.com/api/policyManagement/policyTransactionsSchedulesApi.html#addTransactionSchedule)[Upload a CSV of schedule items](https://docs.socotra.com/api/policyManagement/policyTransactionsSchedulesApi.html#uploadTransactionSchedule)[Delete an item from schedule](https://docs.socotra.com/api/policyManagement/policyTransactionsSchedulesApi.html#deleteTransactionSchedule)[Update a schedule item](https://docs.socotra.com/api/policyManagement/policyTransactionsSchedulesApi.html#updateTransactionSchedule)## Fetch[](https://docs.socotra.com#fetch)

`GET /policy/{tenantLocator}/transactions/{locator}/schedules`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

requiredstaticElementLocator stringcomplexData booleanelementType stringmaxValidationErrors intscheduleItemType string

`GET /policy/{tenantLocator}/transactions/{locator}/schedules/{staticElementLocator}`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| staticElementLocator | path | string | required |
| lastSeenLocator | query | string? | optional |

## Updating[](https://docs.socotra.com#updating)

`PUT /policy/{tenantLocator}/transactions/{locator}/schedules/{staticElementLocator}`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| staticElementLocator | path | string | required |

API requests to add items to a schedule are limited to 500 items

`POST /policy/{tenantLocator}/transactions/{locator}/schedules/{staticElementLocator}`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| staticElementLocator | path | string | required |

CSV for bulk upload of schedule items only support flat item data structures i.e. no nested objects in the schedule definition.

`DELETE /policy/{tenantLocator}/transactions/{locator}/schedules/{staticElementLocator}`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| staticElementLocator | path | string | required |

Delete individual items from a schedule by specifying their locator within the string array of the request.

`PATCH /policy/{tenantLocator}/transactions/{locator}/schedules/{staticElementLocator}`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |
| staticElementLocator | path | string | required |
