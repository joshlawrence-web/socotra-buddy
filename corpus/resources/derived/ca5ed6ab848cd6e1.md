# Installment Lattices API[](https://docs.socotra.com#installment-lattices-api)

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Installment Lattices for a Policy](https://docs.socotra.com/api/billing/installmentLatticesApi.html#fetchInstallmentLatticesByPolicyLocator)[Fetch Settings for an Installment Lattice](https://docs.socotra.com/api/billing/installmentLatticesApi.html#fetchInstallmentLatticeSettings)`GET /billing/{tenantLocator}/installmentLattices/quotes/{quoteLocator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| quoteLocator | path | string | required |

Security Group:installment-lattices Permission:read

`GET /billing/{tenantLocator}/installmentLattices/policies/{policyLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| policyLocator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:installment-lattices Permissions:read,list

requiredlocator stringaccountLocator stringeffectiveTime datetimecurrency stringtimezone stringreversalLattice booleantermEndTime datetimetermStartTime datetimecreatedAt datetimecreatedBy uuidoptionalpolicyLocator string?termLocator string?basedOnLocator string?quoteLocator string?settingsLocator string?

requireddueTime datetimegenerateTime datetimeautopayTime datetimecoverageDuration numbercoverageEndTime datetimecoverageStartTime datetimeinstallmentDuration numberinstallmentEndTime datetimeinstallmentStartTime datetimenormalizedWeight number

`GET /billing/{tenantLocator}/settings/{locator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

Security Group:settings Permission:read

requiredanchorMode Enum generateDay | termStartDay | dueDaycadence Enum none | fullPay | weekly | everyOtherWeek | monthly | quarterly | semiannually | annually | thirtyDays | everyNDaysdueLeadDays intgenerateLeadDays intinstallmentWeights number[]optionalanchorTime datetime?anchorType Enum? none | dayOfMonth | anchorTime | dayOfWeek | weekOfMonthautopayLeadDays number?dayOfMonth int?dayOfWeek Enum? monday | tuesday | wednesday | thursday | friday | saturday | sundaymaxInstallmentsPerTerm int?weekOfMonth Enum? none | first | second | third | fourth | fifth
