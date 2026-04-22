# Moratoriums API (Beta)[](https://docs.socotra.com#moratoriums-api-beta)

Warning

This feature is currently in beta and may be subject to change. Before using it in production, please contact your Socotra representative.

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Existing Moratoriums](https://docs.socotra.com/api/moratoriums/moratoriumsApi.html#fetchMoratoriums)[Get a Policy's Moratorium Status](https://docs.socotra.com/api/moratoriums/moratoriumsApi.html#getPolicyMoratoriumsStatuses)[Get a Quote's Moratorium Status](https://docs.socotra.com/api/moratoriums/moratoriumsApi.html#getQuoteMoratoriumsStatuses)[Add Policy Moratorium Elections](https://docs.socotra.com/api/moratoriums/moratoriumsApi.html#addPolicyMoratoriumElections)[Delete Policy Moratorium Elections](https://docs.socotra.com/api/moratoriums/moratoriumsApi.html#deletePolicyMoratoriumElections)## Create[](https://docs.socotra.com#create)

`POST /config/{tenantLocator}/moratoriums`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |

Security Group:moratoriums Permission:deploy

## Fetch[](https://docs.socotra.com#fetch)

`GET /policy/{tenantLocator}/policies/{locator}/moratoriums`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:policies Permission:moratoriums

`GET /policy/{tenantLocator}/quotes/{locator}/moratoriums`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:quotes Permission:moratoriums

## Make Applicability Election[](https://docs.socotra.com#make-applicability-election)

`PUT /policy/{tenantLocator}/policies/{locator}/moratoriums/elections`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:policies Permission:moratoriums

## Delete Applicability Election[](https://docs.socotra.com#delete-applicability-election)

`DELETE /policy/{tenantLocator}/policies/{locator}/moratoriums/elections`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Request:string[]

Security Group:policies Permission:moratoriums

requiredapplicable booleanapplicationMode Enum mandatory | optIn | optOuteligible booleaninScope boolean

requiredeffectiveTime datetimeapplicationMode Enum mandatory | optIn | optOut

Indicates whether the moratorium applies to all eligible policies or whether there is an option to opt in or out.policyHoldScope[PolicyHoldScopeRef]

Must be at least one of either policyHoldScope or billingHoldScope.policyMatchCriteria[MoratoriumPolicyMatchCriteriaRef]

The criteria used to identify which policies are eligible for the moratorium.type stringoptionaldisplayName string?endTime datetime?

The time the moratorium ends. This can be set after creation and updated to earlier or later.description string?effectiveTimeWaived boolean?

Indicates whether eligible policies issued after the moratorium effectiveTime are affected.

requiredallowStaticData booleantransactionCategory Enum[] issuance | change | renewal | cancellation | reinstatement | reversal | aggregatetransactionType string[]optionaldisplayName string?
