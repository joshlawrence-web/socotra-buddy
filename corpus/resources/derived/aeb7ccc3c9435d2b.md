# Moratoriums Billing Recovery (Beta)[](https://docs.socotra.com#moratoriums-billing-recovery-beta)

Warning

This feature is currently in beta and may be subject to change. Before using it in production, please contact your Socotra representative.

## Overview[](https://docs.socotra.com#overview)

Billing workflows such as invoice generation, delinquency, and autopay will resume when their scheduled jobs execute and deferred work queues are processed.

### Invoicing[](https://docs.socotra.com#invoicing)

Upon resumption of invoice generation, a single catchup invoice will be generated containing all receivable amounts that would have been invoiced during the moratorium period. If specified in the `billingHoldScope`

object, this catchup invoice will have a `dueTime`

scheduled based on the moratorium’s `endTime`

plus `deferredInvoiceDueOffsetDays`

. Otherwise, the invoice will be scheduled according to the applicable installment plan.

Depending on the volume of policies affected by a given moratorium, the catchup invoice may take some time to generate, with all invoices expected to be generated within 24 hours of the expiry of the moratorium.

### Auto Pay[](https://docs.socotra.com#auto-pay)

Auto-Pay functionality applies exclusively to invoices that have already been generated. In scenarios where invoice generation has been suspended, no new invoices will be created, eliminating any Auto-Pay concerns.

For existing invoices, whether generated prior to the moratorium becoming effective, or created because invoice generation was not suspended, the following behavior applies when Auto-Pay is suspended:

When an invoice’s scheduled Auto-Pay execution time is reached, the system will automatically defer the payment attempt by 24 hours. This process continues daily until the moratorium is lifted. During each deferral, the system recognizes that the policy is subject to an active moratorium and postpones the Auto-Pay attempt accordingly.

### Deliquency[](https://docs.socotra.com#deliquency)

Delinquency entities for policies governed by the moratorium will continue to be created during suspension but will remain in the `preGrace`

state. Existing delinquencies in the `inGrace`

state will maintain that status until their `graceEndAt`

time is reached, at which point they will revert to the `preGrace`

state.

## Billing Lifecycle Jobs[](https://docs.socotra.com#billing-lifecycle-jobs)

Details of rescheduled autopay jobs can be found by fetching the [lifecycle job data](https://docs.socotra.com/api/configurationAndDevelopment/jobsApi.html#fetchInvoiceLifecycleJobData) for an invoice.

Get the list of suspended delinquencies using a `policyLocator`

or `delinquencyLocator`

.

`GET /billing/{tenantLocator}/delinquencies/suspended/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| delinquencyLocator | query | string? | optional |
| policyLocator | query | string? | optional |
| offset | query | int? | optional |
| count | query | int? | optional |

requiredpolicyLocator stringdelinquencyLocator stringstartTime datetimeendTime datetimemoratoriumType string

`GET /billing/{tenantLocator}/jobs/delinquencies/invoices/{invoiceLocator}/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| invoiceLocator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |
| extended | query | boolean? | optional |

`GET /billing/{tenantLocator}/jobs/delinquencies/moratoriums/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| offset | query | int? | optional |
| count | query | int? | optional |

requiredworkflowJobLocator stringworkflowType Enum DELINQUENCY_MORATORIUM_EXECUTION | INVOICE_GENERATION | INVOICE_LIFECYCLE | LATTICE_AND_INSTALLMENTS_GENERATION | PAYMENT_EXECUTIONcreatedAt datetimeoptionalcompletedAt datetime?

requiredstartTime datetimeerror stringfinishTime datetimestatus Enum queued | finished | failed | running

`POST /billing/{tenantLocator}/jobs/delinquencies/moratoriums`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
