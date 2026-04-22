# Billing API Index[](https://docs.socotra.com#billing-api-index)

## Main Index[](https://docs.socotra.com#main-index)

## Policy Service Endpoints[](https://docs.socotra.com#policy-service-endpoints)

The following endpoints are used to update billing parameters but are hosted on their respective services:

`PATCH /policy/{tenantLocator}/accounts/{locator}/billingLevel`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:accounts Permission:write

`PATCH /policy/{tenantLocator}/policies/{locator}/billingLevel`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:policies Permission:write

`PATCH /policy/{tenantLocator}/quotes/{locator}/billingLevel`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:quotes Permission:write
