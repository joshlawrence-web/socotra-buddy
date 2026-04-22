# Installments API[](https://docs.socotra.com#installments-api)

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Installments for a Policy](https://docs.socotra.com/api/billing/installmentsApi.html#fetchInstallmentsForPolicy)[Fetch Installments for a Policy Transaction](https://docs.socotra.com/api/billing/installmentsApi.html#fetchInstallmentsForPolicyTransaction)[Preview Installments for a Stateless Quote](https://docs.socotra.com/api/billing/installmentsApi.html#previewInstallmentsForStatelessQuote)`GET /billing/{tenantLocator}/installments/quotes/{quoteLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| quoteLocator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:installments Permissions:read,list

`GET /billing/{tenantLocator}/installments/policies/{policyLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| policyLocator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:installments Permissions:read,list

`GET /billing/{tenantLocator}/installments/transactions/{transactionLocator}/list`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| transactionLocator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

Security Group:installments Permissions:read,list

requiredlocator stringaccountLocator stringinstallmentLatticeLocator stringdueTime datetimegenerateTime datetimecurrency stringtimezone stringcoverageDuration numbercoverageEndTime datetimecoverageStartTime datetimeinstallmentDuration numberinstallmentEndTime datetimeinstallmentFrameIndex intinstallmentStartTime datetimeupdatedAt datetimeupdatedBy uuidcreatedAt datetimecreatedBy uuidoptionalpolicyLocator string?termLocator string?transactionLocator string?invoiceLocator string?migratedFromInstallmentLocator string?quoteLocator string?reversalOfInstallmentLocator string?autopayTime datetime?

requiredlocator stringchargeLocator stringelementLocator stringelementStaticLocator stringinstallmentLocator stringamount numberchargeCategory stringchargeType stringcreatedAt datetimecreatedBy uuidoptionalinvoiceItemLocator string?reversalOfInstallmentItemLocator string?

`GET /billing/{tenantLocator}/installments/quotes/statelessPreview`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| quotePreviewRequest | query |
|

Security Group:installments Permission:read

requiredaccountLocator stringproductName stringtermEndTime datetimetermStartTime datetimeoptionalcurrency string?durationBasis Enum? years | months | weeks | days | hourstimezone string?invoiceFeeAmount number?

requiredamount numberchargeType stringoptionalelementLocator string?elementStaticLocator string?

requiredaccountLocator stringdurationBasis Enum years | months | weeks | days | hourspersistedInstallmentLocators string[]optionalpolicyLocator string?transactionLocator string?quoteLocator string?

optionalpolicyLocator string?transactionLocator string?elementStaticLocator string?timezone string?invoicing Enum? immediate | next | scheduled
