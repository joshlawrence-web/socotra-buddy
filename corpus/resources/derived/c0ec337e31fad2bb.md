# Release Notes Archive[](https://docs.socotra.com#release-notes-archive)

## September 11, 2024[](https://docs.socotra.com#september-11-2024)

On

[PolicyTransactionResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#PolicyTransactionResponse), the property`acceptedTime`

has been added, the properties`aggregatedTransactions`

and`changeInstructions`

have now marked as optional.On

[QuoteResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteResponse), the deprecated property`boundTime`

has been removed in favor of the new property`acceptedTime`

.On

[TransactionPriceResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#TransactionPriceResponse), the property`aggregatedTransactions`

is now marked as optional.

## September 4, 2024[](https://docs.socotra.com#september-4-2024)

### Optional Properties[](https://docs.socotra.com#optional-properties)

The following properties are now marked as optional:

[AccountResponse](https://docs.socotra.com/api/accounts/accountsApi.html#AccountResponse):`autoRenewalPlanName`

,`delinquencyPlanName`

,`excessCreditPlanName`

,`shortfallTolerancePlanName`

,`invoiceDocument`

,`preferences`

,`region`

[QuoteCreateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteCreateRequest):`durationBasis`

,`billingLevel`

,`billingTrigger`

,`region`

[ElementRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ElementRef):`coverageTerms`

,`data`

[ElementResponse](https://docs.socotra.com/api/quotes/quotesApi.html#ElementResponse):`coverageTerms`

,`data`

[TenantResponse](https://docs.socotra.com/api/businessAccounts/tenantManagementApi.html#TenantResponse):`description`

[QuoteResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteResponse):`static`

[AccountCreateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountCreateRequest):`region`

[AccountUpdateReplaceDataRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateReplaceDataRequest):`region`


### Billing Triggers[](https://docs.socotra.com#billing-triggers)

The “Billing Trigger” setting is being removed, and the following entities now have the property `billingTrigger`

deprecated.

In addition:

On

[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef)and[ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef),`defaultBillingTrigger`

is deprecated.The endpoint

`updatePolicyBillingTrigger`

is deprecated.The entity

`BillingTriggerUpdateRequest`

is deprecated.

### Other Change[](https://docs.socotra.com#other-change)

On

[DocumentSummary](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#DocumentSummary), the property`documentInstanceState`

has been added, and the equivalent property`state`

has been deprecated.

## August 28, 2024[](https://docs.socotra.com#august-28-2024)

The following state properties have been changed, from

`state`

:[AccountResponse](https://docs.socotra.com/api/accounts/accountsApi.html#AccountResponse):`accountState`

[QuickQuoteResponse](https://docs.socotra.com/api/quickQuotes/quickQuotesApi.html#QuickQuoteResponse):`quickQuoteState`

[QuickQuotePriceResponse](https://docs.socotra.com/api/quickQuotes/quickQuotesApi.html#QuickQuotePriceResponse):`quickQuoteState`

[InvoiceResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceResponse):`invoiceState`

[DocumentInstanceResponse](https://docs.socotra.com/api/documents/documentsApi.html#DocumentInstanceResponse):`documentInstanceState`


The endpoints

[Preview Invoices for Quote](https://docs.socotra.com/api/billing/invoicesApi.html#previewInvoicesForQuote)and[Preview Invoices for Transaction](https://docs.socotra.com/api/billing/invoicesApi.html#previewInvoicesForTransaction)have had the property`includeZeroAmountInvoices`

added, and`excludeOtherPolicies`

has been removed.The endpoint

[Fetch Transaction Segments](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchTransactionSegments)has been deprecated in favor of[Fetch Transaction Segment](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchTransactionSegment)because transactions can have a maximum of a single segment.The entity

[DocumentInstanceResponse](https://docs.socotra.com/api/documents/documentsApi.html#DocumentInstanceResponse)has new properties`category`

and`external`

.

## August 21, 2024[](https://docs.socotra.com#august-21-2024)

### Diaries[](https://docs.socotra.com#diaries)

[Diaries](https://docs.socotra.com/api/auxData/diaryApi.html) are a new feature that enables a running narrative to be attached to individual entities. The following endpoints have been added:

The following entities are used in the above endpoints:

For now, diaries are enabled for quotes, policies, and policy transactions. Other entities will be enabled in the future.

See the [Diaries Feature Guide](https://docs.socotra.com/featureGuide/workManagement/diaries.html) for more information.

### Regions[](https://docs.socotra.com#regions)

Regions are now supported. The new `region`

property has been added to:

Also, `defaultRegion`

has been added to [ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef).

### Changes to Paged List Fetch Semantics[](https://docs.socotra.com#changes-to-paged-list-fetch-semantics)

When fetching entities with any of the following endpoints, a new query parameter is available called `extended`

. Setting `extended`

to true means that the return object will not be a bare array of entities, but rather a List Contents object that includes an indicator that the list is complete. The following endpoints have been changed:

[Fetch Quotes for Account](https://docs.socotra.com/api/accounts/accountsApi.html#fetchQuotesForAccount),[Fetch All Quotes In Group](https://docs.socotra.com/api/quotes/quotesApi.html#fetchAllQuotesInGroup), and[Fetch Quotes In a Tenant](https://docs.socotra.com/api/quotes/quotesApi.html#fetchQuotesInATenant)return[QuoteListResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteListResponse).[Fetch Multiple Quick Quotes](https://docs.socotra.com/api/quickQuotes/quickQuotesApi.html#fetchMultipleQuickQuotes)and[Fetch Quick Quotes for a Group](https://docs.socotra.com/api/quickQuotes/quickQuotesApi.html#fetchQuickQuotesForAGroup)return[QuickQuoteListResponse](https://docs.socotra.com/api/quickQuotes/quickQuotesApi.html#QuickQuoteListResponse).[Fetch Policy Snapshots for an Account](https://docs.socotra.com/api/accounts/accountsApi.html#fetchPolicySnapshotsForAnAccount)returns[PolicySnapshotListResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicySnapshotListResponse).[Fetch Issued Transactions](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchIssuedTransactions)returns[PolicyTransactionListResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#PolicyTransactionListResponse).[Fetch Multiple Terms](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#fetchMultipleTerms)returns[TermListResponse](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#TermListResponse).

Note

Later, the `extended`

property will be removed and the default behavior will be as if it were `true`

.

### Auto Transaction Rebasing[](https://docs.socotra.com#auto-transaction-rebasing)

Before, transactions were always invalidated when a transaction on another branch became issued. Now, these transactions are automatically rebased on to the new, latest issued transaction. This behavior can be bypassed by settng the `autoRebase`

query paramter to `false`

when using the [Issue Transaction](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#issueTransaction) endpoint.

### Other Changes[](https://docs.socotra.com#other-changes)

The following entity properties have been marked as optional:

[AuthTokenResponse](https://docs.socotra.com/api/businessAccounts/authenticationApi.html#AuthTokenResponse):`permissions`

and`tenants`

[ElementResponse](https://docs.socotra.com/api/quotes/quotesApi.html#ElementResponse):`coveragesTerms`

and`elements`

[PolicyResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicyResponse):`branchHeadTransactionLocators`


## July 31, 2024[](https://docs.socotra.com#july-31-2024)

### Quick Quotes[](https://docs.socotra.com#quick-quotes)

[Quick Quotes](https://docs.socotra.com/api/quickQuotes/quickQuotesApi.html) are a lightweight mechanism for quotation without full underwriting support or document generation. Element extension data for quick quotes can be a subset of that used on a full quote.

The following endpoints have been added:

In support of the above endpoints, the following new entities are used:

### Account Level Billing[](https://docs.socotra.com#account-level-billing)

Account level billing is activated by setting the `billingLevel`

of the account, policy, or quote to `account`

. If a policy or quote uses `inherit`

for the `billingLevel`

, it will defer to the account for the setting.

The following endpoints have been added to modify the billing level:

Each of these endpoints takes a [UpdateBillingLevelRequest](https://docs.socotra.com/api/accounts/accountsApi.html#UpdateBillingLevelRequest) entity.

In addition, the following entities have added a `billingLevel`

property:

### Policy Transaction Branching[](https://docs.socotra.com#policy-transaction-branching)

Policy transaction branching is done by setting the `baseLocator`

of the transaction to a transaction other than the most recently created transaction. The following endpoints that create policy transactions now have a `baseLocator`

parameter:

And the following entity has a `baseLocator`

property:

### Configuration Changes[](https://docs.socotra.com#configuration-changes)

Added the property

`delinquencyLevel`

, and removed properties`baseLapseOn`

and`lapseConflictHandling`

from[DelinquencyPlanRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#DelinquencyPlanRef)Added the property

`defaultBackdatedInstallmentsBilling`

to[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef).Deprecated the

`billingPlans`

and`defaultBillingPlan`

properties on[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef), and`defaultBillingPlan`

on[ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef). These will be removed in an upcoming release.

### Other Changes[](https://docs.socotra.com#id1)

Endpoints which return a streaming response now show the type of object in the stream. So

[StreamingResponseBody](https://docs.socotra.com/api/resources/documentResourcesApi.html#StreamingResponseBody)now is shown as`StreamingResponseBody<string>`

,`StreamingResponseBody<ZipFile>`

, etc.The

[InvoiceItemResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceItemResponse)’s`installmentItemsLocators`

property has been renamed to`installmentItemLocators`

, and has added properties`invoiceLocator`

and`transactionLocator`

. Also, the`reversalOfLocator`

property has been removed.Added a

`timezone`

property to[InvoiceResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceResponse)Added the

`preemptingLapseTransactionLocator`

property to[DelinquencyReference](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencyReference).Added properties

`realizedAt`

,`reversalReason`

, and`reversedAt`

to[CreditResponse](https://docs.socotra.com/api/billing/creditsApi.html#CreditResponse).Added the boolean property

`reversalLattice`

to[InstallmentLatticeResponse](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentLatticeResponse), and made the`settingsLocator`

property optional.On

[QuoteResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteResponse)and[QuoteGroupAssignmentRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteGroupAssignmentRequest), renamed the`quoteGroupLocator`

property to`groupLocator`

.On

[PolicyResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicyResponse), added the properties`latestTermLocator`

and`billingLevel`

.On

[AccountResponse](https://docs.socotra.com/api/accounts/accountsApi.html#AccountResponse),[AccountCreateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountCreateRequest),[AccountUpdateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateRequest), and[AccountUpdateReplaceDataRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateReplaceDataRequest), added the properties`billingLevel`

and`invoiceDocument`

.Added the

[Fetch Invoices for Account](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoicesForAccount)endpoint.

## July 24, 2024[](https://docs.socotra.com#july-24-2024)

*Internal changes only for this release.*

## July 1, 2024[](https://docs.socotra.com#july-1-2024)

### Stateless Operations[](https://docs.socotra.com#stateless-operations)

Stateless operations are a way to determine the validatability, pricing, and underwriting for a quote or policy transaction without changing its state. The following endpoints now have a `stateless`

parameter added to generate the results of the call without a state change:

Other endpoints will also be updated with a `stateless`

parameter in upcoming releases.

### Invoices and Installments[](https://docs.socotra.com#invoices-and-installments)

On

[InvoiceItemResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceItemResponse), added new properties`invoiceLocator`

and`transactionLocator`

, and changed the`installmentItemsLocators`

property to be called`installmentItemLocators`

, and made the`elementStaticLocator`

property required.On

[InvoiceResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceResponse), made the`startTime`

and`endtime`

properties required, and changed the type of the`currency`

property to`string`

.On

[InstallmentItem](https://docs.socotra.com/api/billing/installmentsApi.html#InstallmentItem), removed the property`reversalOfLocator`

.On

[InstallmentLatticeResponse](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentLatticeResponse), added the property`reversalLattice`

, and made the`settingsLocator`

property required.

### Other Changes[](https://docs.socotra.com#id2)

Added a new

[Fetch Invoice Details](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoiceDetails)endpoint for retreiving granular information about the contents of invoices. The response includes the new entities[InvoiceDetailsResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceDetailsResponse),[PolicyInvoiceSummary](https://docs.socotra.com/api/billing/invoicesApi.html#PolicyInvoiceSummary),[InvoiceItemSummary](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceItemSummary), and[InstallmentItemSummary](https://docs.socotra.com/api/billing/invoicesApi.html#InstallmentItemSummary).Added the

[Preview Invoices for Quote](https://docs.socotra.com/api/billing/invoicesApi.html#previewInvoicesForQuote)endpoint, with[InvoicePreviewResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoicePreviewResponse)and[InvoiceItemPreview](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceItemPreview)entities.Added the

[Fetch Preferences for a Transaction](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchPreferencesForATransaction)endpoint.Added the property

`preemptingLapseTransactionLocator`

to[DelinquencyReference](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencyReference), which indicates that some other delinquency’s lapse transaction has taken precedence over this delinquency’s lapse transaction.Added the property

`delinquencylevel`

to[DelinquencySettings](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencySettings)On

[DelinquencyPlanRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#DelinquencyPlanRef), added the property`delinquencyLevel`

and removed the properties`baseLapseOn`

and`lapseConflictHandling`

.On

[PolicyResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicyResponse), added the property`latestTermLocator`

and made the`startTime`

and`endTime`

properties required.On

[QuoteGroupAssignmentRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteGroupAssignmentRequest), changed the name of the`quoteGroupLocator`

property to`groupLocator`

.

## June 10, 2024[](https://docs.socotra.com#june-10-2024)

### Policies[](https://docs.socotra.com#policies)

Added the properties

`startTime`

and`endTime`

to[PolicyResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicyResponse). These indicate the start and end of the policy based on issued transactions only.

### Invoices and Payments[](https://docs.socotra.com#invoices-and-payments)

Added endpoint

[Fetch Invoices Targeted By a Payment](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoicesTargetedByAPayment)Added endpoint

[Fetch Invoices Targeted By a Credit Distribution](https://docs.socotra.com/api/billing/creditDistributionApi.html#fetchInvoicesTargetedByACreditDistribution)Added the property

`unsettledTime`

to[InvoiceResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceResponse), to indicate when a settled invoice became unsettled due to a payment reversal.The property

`elementStaticLocator`

has been added to the[InvoiceItemResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceItemResponse)entity.

### Installments[](https://docs.socotra.com#installments)

The

`reversalOfTransactionLocator`

,`tenantLocator`

,`invalidated`

,`originationType`

, and`refused`

properties have been removed from[Installment](https://docs.socotra.com/api/billing/installmentsApi.html#Installment)The

`reversedByInstallmentItemLocator`

and`tenantLocator`

properties have been removed from[InstallmentItem](https://docs.socotra.com/api/billing/installmentsApi.html#InstallmentItem)The

`tenantLocator`

property has been removed from[InstallmentLatticeResponse](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentLatticeResponse)

### Stateless Operations[](https://docs.socotra.com#id3)

These endpoints now have a boolean `stateless`

property to allow calculation of pricing or underwriting data without changing the state of the associated quote or policy:

### Underwriting[](https://docs.socotra.com#underwriting)

The responses for quote and policy transaction underwriting have been changed:

[Underwrite Quote](https://docs.socotra.com/api/quotes/quotesApi.html#underwriteQuote)now returns a[QuoteUnderwritingResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteUnderwritingResponse)[Underwrite Transaction](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#underwriteTransaction)now returns a[TransactionUnderwritingResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#TransactionUnderwritingResponse)

### Accounting[](https://docs.socotra.com#accounting)

The “Cash” T-Accounts that represent cash inflows and outflows from the system are now managed at the customer account level.

These are accessed through the new

`fetchALedgerCashAccount`

and[Fetch Multiple Ledger Cash Accounts](https://docs.socotra.com/api/accounting/accountingApi.html#fetchMultipleLedgerCashAccounts)endpoints.The tenant-wide cash account has been removed and so the

`GET /billing/{tenantLocator}/accounting/ledgerAccounts/cash`

endpoint has been removed as well.

### Delinquency[](https://docs.socotra.com#delinquency)

The properties

`graceEndAt`

and`lapseTransactionEffectiveDate`

properties have been added to[DelinquencyResponse](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencyResponse)The

`references`

property is now optional on[DelinquencyResponse](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencyResponse)On

[DelinquencyPlanRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#DelinquencyPlanRef)the properties`advanceLapseTo`

and`lapseTransactionType`

are now optional.The properties

`executedAt`

and`reversedAt`

have been added to[CreditDistributionResponse](https://docs.socotra.com/api/billing/creditDistributionApi.html#CreditDistributionResponse)and[PaymentResponse](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentResponse)

### Aux Data[](https://docs.socotra.com#aux-data)

On

[AuxDataResponse](https://docs.socotra.com/api/auxData/auxDataApi.html#AuxDataResponse)the property`auxDataSettingsName`

is now optional.On

[AuxDataKey](https://docs.socotra.com/api/auxData/auxDataApi.html#AuxDataKey)the`auxDataSettingsName`

property is now optional.

### Data Extension Constraints[](https://docs.socotra.com#data-extension-constraints)

These [Data Extension Constraints](https://docs.socotra.com/configuration/dataExtensions/dataExtensionConstraints.html) endpoints are now accessed with POST API calls:

### Other Changes[](https://docs.socotra.com#id4)

Added the parameter

`includeReversed`

to the[Fetch Payments for an Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#fetchPaymentsForAnInvoice),[Fetch Credits for an Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#fetchCreditsForAnInvoice), and[Fetch Credit Distributions for an Invoice](https://docs.socotra.com/api/billing/creditDistributionApi.html#fetchCreditDistributionsForAnInvoice)endpoints to include those response items that have been previously reversed.Added the property

`preferences`

to[TransactionSnapshotResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#TransactionSnapshotResponse).Added the property

`searchSummary`

to[SearchResultResponse](https://docs.socotra.com/api/search/searchApi.html#SearchResultResponse).Removed the property

`transactionLocator`

from[SegmentResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#SegmentResponse).Removed the properties

`rootLocator`

and`tenantLocator`

from[ElementResponse](https://docs.socotra.com/api/quotes/quotesApi.html#ElementResponse).Added the property

`updatedAt`

to[TenantResponse](https://docs.socotra.com/api/businessAccounts/tenantManagementApi.html#TenantResponse).On

[ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef)the properties`defaultAutoRenewalPlan`

,`defaultDelinquencyPlan`

, and`defaultShortfallTolerancePlan`

are now optional.

## May 23, 2024[](https://docs.socotra.com#may-23-2024)

### Users[](https://docs.socotra.com#users)

Added the

[Fetch Multiple Basic Users](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#fetchMultipleBasicUsers)endpoint to return streamlined user responses, which allows for a larger page size. This endpoint returns an array of[BasicUserResponse](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#BasicUserResponse)entities.

### Excess Credits[](https://docs.socotra.com#excess-credits)

The *Excess Credits* feature is forthcoming to handle excess customer credits held in a credit balance.

Added the

`excessCreditPlans`

and`defaultExcessCreditPlan`

properties to[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef), and added with the[ExcessCreditPlanRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ExcessCreditPlanRef)entity.Added the

`excessCreditPlanName`

property to[AccountCreateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountCreateRequest),[AccountResponse](https://docs.socotra.com/api/accounts/accountsApi.html#AccountResponse),[AccountUpdateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateRequest), and[AccountUpdateReplaceDataRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateReplaceDataRequest).

### Open API Definitions[](https://docs.socotra.com#open-api-definitions)

A top level property in the [ Open API definition file](https://docs.socotra.com/_downloads/socotra-openapi.json) was erronously called

`externalDocuments`

rather than its proper name `externalDocs`

. This has been corrected. (This property is not currenly used as so contains an empty array.)### Other Changes[](https://docs.socotra.com#id5)

Clarified that the

`references`

property of[DelinquencyResponse](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencyResponse)will only be populated when fetching a single delinquency entity. Accordingly marked`references`

as optional.Renamed the

`listByTransactionLocator`

endpoint to[Fetch Installments for Policy Transaction](https://docs.socotra.com/api/billing/installmentsApi.html#fetchInstallmentsForPolicyTransaction)The

[DocumentInstanceResponse](https://docs.socotra.com/api/documents/documentsApi.html#DocumentInstanceResponse)entity has the following properties marked as optional:`policyLocator`

,`referenceDocumentLocator`

,`segmentLocator`

,`termLocator`

,`transactionLocator`

,`name`

,`staticName`

,`documentFormat`

,`processingErrors`

,`readyAt`

, and`createdBy`

.

## May 20, 2024[](https://docs.socotra.com#may-20-2024)

### Event Stream Data Definition[](https://docs.socotra.com#event-stream-data-definition)

Information about the data contained within each payload is now on the

[Event Definitions Page](https://docs.socotra.com/configuration/generalTopics/eventDefinitions.html).

## May 17, 2024[](https://docs.socotra.com#may-17-2024)

### Deprecations[](https://docs.socotra.com#deprecations)

The following entity properties are now `deprecated`

and will be removed in a future release:

[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef):`defaultAnchorMode`

,`defaultBillingLevel`

,`defaultDueLeadDays`

,`defaultLapseType`

,`regions`

[ChargeRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ChargeRef):`displayName`

[ElementRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ElementRef):`pluralType`

[ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef):`pluralType`

[ParamsChangeInstructionCreateRequest](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#ParamsChangeInstructionCreateRequest):`inheritSettings`

,`billingModeChange`

[ParamsChangeInstructionResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#ParamsChangeInstructionResponse):`inheritSettings`

,`billingModeChange`


### Static Data[](https://docs.socotra.com#static-data)

Added the parameter

`includeStaticData`

to the[Fetch Quotes for Account](https://docs.socotra.com/api/accounts/accountsApi.html#fetchQuotesForAccount)and[Fetch Policies for Account](https://docs.socotra.com/api/accounts/accountsApi.html#fetchPoliciesForAccount)endpoints.

### Other Changes[](https://docs.socotra.com#id6)

On

[ParamsChangeInstructionCreateRequest](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#ParamsChangeInstructionCreateRequest)and[ParamsChangeInstructionResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#ParamsChangeInstructionResponse):The

`triggerBillingChange`

property has been added, to replace`billingModeChange`

The

`preferences`

and`newPolicyEndTime`

properties are now optional.


## May 15, 2024[](https://docs.socotra.com#may-15-2024)

### Renewal Management and Auto-Renewal[](https://docs.socotra.com#renewal-management-and-auto-renewal)

There is a new

[Renewal Management API](https://docs.socotra.com/api/policyManagement/renewalManagementApi.html)which supports the upcoming renewal management feature, including automatic renewal functionality.A feature guide for renewal management is forthcoming.


### Resources[](https://docs.socotra.com#resources)

Added the

`byStaticName`

and`date`

parameter to the[Fetch Resource](https://docs.socotra.com/api/resources/resourceServiceApi.html#fetchResource)and[Fetch Secret](https://docs.socotra.com/api/resources/secretsApi.html#fetchSecret)endpoints for finer control of resource retreival.The

[Fetch Document Template](https://docs.socotra.com/api/resources/documentResourcesApi.html#fetchDocumentTemplate)endpoint now returns a streaming response rather than a`string`

.

### Policy Snapshots[](https://docs.socotra.com#policy-snapshots)

Added the

[Fetch Policy Snapshots for an Account](https://docs.socotra.com/api/accounts/accountsApi.html#fetchPolicySnapshotsForAnAccount)endpoint.Added document information with the

`documentSummary`

property on[SubsegmentSummary](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#SubsegmentSummary)

### Credits[](https://docs.socotra.com#credits)

Added the

[Fetch Credits](https://docs.socotra.com/api/billing/creditsApi.html#fetchCredits)endpoint to fetch credits across an entire tenant.

### “List” Endpoints[](https://docs.socotra.com#list-endpoints)

Changed the path to the following endpoints that return multiple endpoints for greater consistency:

[Fetch Payments for an Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#fetchPaymentsForAnInvoice):`/billing/{tenantLocator}/invoices/{locator}/payments/list`

[Fetch Credits for an Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#fetchCreditsForAnInvoice):`/billing/{tenantLocator}/invoices/{locator}/credits/list`

[Fetch Credit Distributions for an Invoice](https://docs.socotra.com/api/billing/creditDistributionApi.html#fetchCreditDistributionsForAnInvoice)`/billing/{tenantLocator}/invoices/{locator}/creditDistributions/list`


### Other Changes[](https://docs.socotra.com#id7)

[ElementResponse](https://docs.socotra.com/api/quotes/quotesApi.html#ElementResponse)now has an`originalEffectiveTime`

property which shows when that element was first added to the policy.On the

[Fetch Term Summary By Term Number](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#fetchTermSummaryByTermNumber)endpoint, changed the`number`

parameter to`termNumber`

.Added a

`description`

parameter to the[Create Tenant](https://docs.socotra.com/api/businessAccounts/tenantManagementApi.html#createTenant)endpoint.On the

[Fetch Invoices for Policy](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoicesForPolicy)and[Fetch Invoices for Quote](https://docs.socotra.com/api/billing/invoicesApi.html#fetchInvoicesForQuote)endpoints, added the`includeZeroAmountInvoices`

parameter for filtering. The default is`false`

.On

[UnderwritingFlagResponse](https://docs.socotra.com/api/quotes/quotesApi.html#UnderwritingFlagResponse), removed properties`createdBy`

,`createdTime`

,`clearedBy`

`clearedTime`

.On

[TransactionPriceResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#TransactionPriceResponse), changed the`pricingItems`

property to now be`charges`

.On

[InstallmentSettings](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentSettings), the`maxInstallmentsPerTerm`

property is now optional.

## May 1, 2024[](https://docs.socotra.com#may-1-2024)

### Charges[](https://docs.socotra.com#charges)

On the week of May 6, 2024, there will be a change that requires configuration for which charges can be attached to elements. Each element definition must declare the charges that apply. [ElementRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ElementRef) and [ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef) now have a `charges`

property, which is an array of the charge types.

Important

All the applicable charges *must* be returned by the rating plugin, and *only* those charges can be applied; otherwise, the rating call will fail and the policy transaction or quote will fail to reach the `priced`

state.

### Documents[](https://docs.socotra.com#documents)

Documents may now be managed and retreived by the entity they are attached to with these endpoints:

[Fetch Documents for Quote](https://docs.socotra.com/api/documents/documentsApi.html#fetchDocumentsForQuote)(previously named`fetchDocumentsByQuote`

)[Fetch Documents Job for Quote](https://docs.socotra.com/api/configurationAndDevelopment/jobsApi.html#fetchDocumentsJobForQuote)(previously named`fetchQuoteDocumentsJob`

)[Fetch Multiple Documents Jobs for Quote](https://docs.socotra.com/api/configurationAndDevelopment/jobsApi.html#fetchMultipleDocumentsJobsForQuote)(previously named`getQuoteDocumentsJobs`

)[Trigger Timed Out Documents Job for Quote](https://docs.socotra.com/api/configurationAndDevelopment/jobsApi.html#triggerTimedOutDocumentsJobForQuote)(previously named`triggerTimedOutQuoteJob`

)

The

[DocumentInstanceResponse](https://docs.socotra.com/api/documents/documentsApi.html#DocumentInstanceResponse)property has a new`policyLocator`

property.The

`fetchSource`

endpoint has been renamed to[Fetch Source for Document](https://docs.socotra.com/api/documents/documentsApi.html#fetchSourceForDocument)

## April 28, 2024[](https://docs.socotra.com#april-28-2024)

### Feature Guides[](https://docs.socotra.com#feature-guides)

New feature guides have been added for these topics:

Along with these is an entirely set of configuration guides for plugins, including [rating](https://docs.socotra.com/configuration/plugins/rating.html), [validation](https://docs.socotra.com/configuration/plugins/validation.html), [underwriting](https://docs.socotra.com/configuration/plugins/underwriting.html), [precommit](https://docs.socotra.com/configuration/plugins/precommit.html), and [more](https://docs.socotra.com/configuration/plugins/pluginsTopicsIndex.html).

### Search[](https://docs.socotra.com#search)

Search now has provisions for opting entity properties into or out of the search index:

The property

`defaultSearchable`

has been added to[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef),[ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef),[ElementRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ElementRef),[AccountRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#AccountRef), and[DataTypeRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#DataTypeRef).The property

`searchable`

has been added to[PropertyRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#PropertyRef).

### Password Policies[](https://docs.socotra.com#password-policies)

Password policies now have editable settings:

The

[Fetch Password Policy](https://docs.socotra.com/api/configurationAndDevelopment/passwordsApi.html#fetchPasswordPolicy)endpoint can be used to find and update the individual settings. The payloads for these are[PasswordPolicyResponse](https://docs.socotra.com/api/configurationAndDevelopment/passwordsApi.html#PasswordPolicyResponse)and[PasswordPolicyUpdateRequest](https://docs.socotra.com/api/configurationAndDevelopment/passwordsApi.html#PasswordPolicyUpdateRequest), respectively.Settings include:

Minimum and maximum overall password length

The minimum number of uppercase letters, lowercase letters, numbers, and/or symbols

password expiration after a given number of days

Restrictions on reusing passwords before they are a certain number of days old



## April 23, 2024[](https://docs.socotra.com#april-23-2024)

### Payments[](https://docs.socotra.com#payments)

Added

[Fetch Payments for an Invoice](https://docs.socotra.com/api/billing/invoicesApi.html#fetchPaymentsForAnInvoice)endpoint.

### Write-Offs[](https://docs.socotra.com#write-offs)

Added fetch endpoints:

### Other Changes[](https://docs.socotra.com#id8)

Added property

`validationResult`

to[PolicyResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicyResponse)and[AccountResponse](https://docs.socotra.com/api/accounts/accountsApi.html#AccountResponse)Added configuration for

`staticData`

to[ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef)Deprecated endpoints

[Fetch Multiple Snapshots](https://docs.socotra.com/api/policyManagement/policiesApi.html#fetchMultipleSnapshots)and[Fetch Quotes In a Tenant](https://docs.socotra.com/api/quotes/quotesApi.html#fetchQuotesInATenant)Added

[Fetch Policy Segment](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchPolicySegment)endpoint and deprecated[Fetch Policy Segment Ex](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchPolicySegmentEx)

### Feature Guides[](https://docs.socotra.com#id9)

Added new feature guides:

## April 17, 2024[](https://docs.socotra.com#april-17-2024)

### Optional and Required Properties[](https://docs.socotra.com#optional-and-required-properties)

The process for determining whether properties on entities were “required” (i.e. must be set on requests, or will always be set on responses) has moved from a manual to automated process. As a result of this some fields have changed from being indicated as required (with no suffix on their type name), or optional (with a `?`

suffix on the type name.)

### Write-Offs[](https://docs.socotra.com#id10)

Added endpoints for write-off of invoices:

### Term Summary[](https://docs.socotra.com#term-summary)

Term Summaries are views of the term based on issued transactions, showing in-force coverage only. This essentially flattens the transactions that affect the term into a single series of segments, such that the segments cover the entire term without overlaps or time periods without segments. This is useful to understand the state of the term without constructing it from the transaction stack.

The [Fetch Term Summary By Term Locator](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#fetchTermSummaryByTermLocator) and [Fetch Term Summary By Term Number](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#fetchTermSummaryByTermNumber) endpoints fetch the [overall term summary](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#TermSummary), and contains summary objects for [segments](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#SubsegmentSummary) and [elements](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#ElementSummary). Extension data and charge information is included in the element summary.

### Other Changes[](https://docs.socotra.com#id11)

The `roundingMode`

property on [PropertyRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#PropertyRef) has changed its enumeration values to use camel case: `ceiling`

, `down`

, `floor`

, `halfDown`

, `halfEven`

, `halfUp-up`


## April 12, 2024[](https://docs.socotra.com#april-12-2024)

### Search[](https://docs.socotra.com#id12)

Added the

[Fetch Additional Search Results By Token](https://docs.socotra.com/api/search/searchApi.html#fetchAdditionalSearchResultsByToken)endpointAdded

`offset`

and`count`

parameters to[Fetch Search Results](https://docs.socotra.com/api/search/searchApi.html#fetchSearchResults)endpointAdded properties

`offset`

,`count`

, and`searchToken`

to[SearchServiceResponse](https://docs.socotra.com/api/search/searchApi.html#SearchServiceResponse), and removed`page`

Renamed the

`locator`

property on[SearchResultResponse](https://docs.socotra.com/api/search/searchApi.html#SearchResultResponse)to`searchEntityLocator`


### Invoicing[](https://docs.socotra.com#invoicing)

Added property

`installmentsItemsLocator`

to[InvoiceResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceResponse), and removed`invoiceLocator`

and`installmentItems`

Added properties

`originationType`

, and`refused`

, and`invalidated`

to[Installment](https://docs.socotra.com/api/billing/installmentsApi.html#Installment)Added property

`autoRenewalLocator`

to[TermResponse](https://docs.socotra.com/api/policyManagement/policyTermsApi.html#TermResponse)

### Other Changes[](https://docs.socotra.com#id13)

Added a

[Reinstatements Feature Guide](https://docs.socotra.com/featureGuide/policyManagement/reinstatements.html)Added the

[Fetch Multiple Snapshots](https://docs.socotra.com/api/policyManagement/policiesApi.html#fetchMultipleSnapshots)endpointRenamed the

`TransactionSnapshot`

entity to[TransactionSnapshotResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#TransactionSnapshotResponse)Added parameter

`accountLocator`

to[Fetch Multiple Payments](https://docs.socotra.com/api/billing/paymentsApi.html#fetchMultiplePayments),[Fetch Multiple Disbursements](https://docs.socotra.com/api/billing/disbursementsApi.html#fetchMultipleDisbursements)and[Fetch Multiple Credit Distributions](https://docs.socotra.com/api/billing/creditDistributionApi.html#fetchMultipleCreditDistributions)endpointsAdded property

`preferences`

to[AccountCreateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountCreateRequest),[AccountUpdateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateRequest),[AccountUpdateReplaceDataRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateReplaceDataRequest), and[AccountResponse](https://docs.socotra.com/api/accounts/accountsApi.html#AccountResponse)

## April 8, 2024[](https://docs.socotra.com#april-8-2024)

### Extension Data Constraints[](https://docs.socotra.com#extension-data-constraints)

Added a new

[Extension Data Constraints Feature Guide](https://docs.socotra.com/configuration/dataExtensions/dataExtensionConstraints.html)feature guide for understanding configuration and use of the contraints feature in building user interfaces.

### Shortfall Management[](https://docs.socotra.com#shortfall-management)

Added new endpoints supporting the ability to write-off shortfalls in payments below a configured threshold:

These endpoints return [ShortfallCreditResponse](https://docs.socotra.com/api/billing/creditsApi.html#ShortfallCreditResponse) object(s).

Also, added the property `shortfallCreditLocators`

to [CreditDistributionResponse](https://docs.socotra.com/api/billing/creditDistributionApi.html#CreditDistributionResponse)

### Quote Groups[](https://docs.socotra.com#quote-groups)

Added endpoints supporting Quote Groups:

Other changes:

Added the ability to assign a quote to a different group when copying, using a

[QuoteGroupAssignmentRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteGroupAssignmentRequest)Added the property

`quoteGroupLocator`

to[QuoteResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteResponse)

### Term Fetch[](https://docs.socotra.com#term-fetch)

Added an endpoint to fetch all terms in a policy:

### Installments[](https://docs.socotra.com#id14)

Added the

`basedOnLocator`

and`effectiveTime`

properties to[InstallmentLatticeResponse](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentLatticeResponse)Added the property

`normalizedWeight`

to[InstallmentLatticeFrame](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentLatticeFrame)

### Policy Transaction Changes[](https://docs.socotra.com#policy-transaction-changes)

Added an endpoint to update the change instructions for a policy transaction based on explicit updates to the new policy segment. This endpoint returns a standard [PolicyTransactionResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#PolicyTransactionResponse) with the `changeInstructions`

property updated:

### Other Changes[](https://docs.socotra.com#id15)

Removed the property

`transactionLocator`

from[EventResponse](https://docs.socotra.com/api/events/eventsApi.html#EventResponse)Changed the type of the

`outcome`

property of[GraceJobData](https://docs.socotra.com/api/configurationAndDevelopment/jobsApi.html#GraceJobData)from an enumeration to a stringAdded the properties

`reversalReason`

and`shortfallCreditLocators`

to[CreditDistributionResponse](https://docs.socotra.com/api/billing/creditDistributionApi.html#CreditDistributionResponse)

## April 1, 2024[](https://docs.socotra.com#april-1-2024)

### Search[](https://docs.socotra.com#id16)

See the new [Search Feature Guide](https://docs.socotra.com/featureGuide/search/search.html) for details about Search including about how to use the [Search API](https://docs.socotra.com/api/search/searchApi.html).

### Events[](https://docs.socotra.com#events)

Added endpoints

[Fetch Event](https://docs.socotra.com/api/events/eventsApi.html#fetchEvent)and[Fetch Events for a Request](https://docs.socotra.com/api/events/eventsApi.html#fetchEventsForARequest)Renamed endpoint

`listEvents`

to[Fetch Multiple Events](https://docs.socotra.com/api/events/eventsApi.html#fetchMultipleEvents)Added the optional field

`transactionLocator`

to[EventResponse](https://docs.socotra.com/api/events/eventsApi.html#EventResponse)

### Elements[](https://docs.socotra.com#elements)

Removed the properties

`locator`

,`tenantLocator`

, and`rootLocator`

.Marked the properties

`staticLocator`

and`elements`

as optional.

On [ElementResponse](https://docs.socotra.com/api/quotes/quotesApi.html#ElementResponse):

Marked the properties

`staticLocator`

,`rootLocator`

, and`elements`

as optional.

### Payments, Credit Distributions, and Disbursements[](https://docs.socotra.com#payments-credit-distributions-and-disbursements)

Added the

[Reverse Payment](https://docs.socotra.com/api/billing/paymentsApi.html#reversePayment)endpoint.Added the

`reversalReason`

and`shortfallCreditLocators`

properties to[PaymentResponse](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentResponse)Added the property

`useDefaultFinancialInstrument`

to[PaymentUpdateRequest](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentUpdateRequest)and[DisbursementUpdateRequest](https://docs.socotra.com/api/billing/disbursementsApi.html#DisbursementUpdateRequest)Added a request body of

[CreditDistributionReverseRequest](https://docs.socotra.com/api/billing/creditDistributionApi.html#CreditDistributionReverseRequest)to[Reverse Credit Distribution](https://docs.socotra.com/api/billing/creditDistributionApi.html#reverseCreditDistribution)

### Installments[](https://docs.socotra.com#id17)

Added properties

`reversalOfInstallmentLocator`

and`reversedByInstallmentLocator`

to[Installment](https://docs.socotra.com/api/billing/installmentsApi.html#Installment)Added properties

`reversalOfInstallmentItemLocator`

and`reversedByInstallmentItemLocator`

to[InstallmentItem](https://docs.socotra.com/api/billing/installmentsApi.html#InstallmentItem)

### Plans and Prferences[](https://docs.socotra.com#plans-and-prferences)

Added the property

`shortfallTolerancePlanName`

to[AccountCreateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountCreateRequest),[AccountUpdateRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateRequest),[AccountUpdateReplaceDataRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateReplaceDataRequest), and[AccountResponse](https://docs.socotra.com/api/accounts/accountsApi.html#AccountResponse)

### Constraints[](https://docs.socotra.com#constraints)

Changed the

[ConditionValue](https://docs.socotra.com/api/resources/tablesApi.html#ConditionValue)entity to use`staticLocator`

instead of`elementLocator`

for referencing elements.

### Resource Groups[](https://docs.socotra.com#resource-groups)

Marked the

`selectionStartTime`

property as`Required`

.

### Accounting[](https://docs.socotra.com#id18)

On

[AccountLineItem](https://docs.socotra.com/api/accounting/accountingApi.html#AccountLineItem)Changed the properties`refLocator`

,`refType`

and`type`

to`referenceLocator`

,`refType`

, and`accountingType`

, respectively.On

[AccountingTransactionResponse](https://docs.socotra.com/api/accounting/accountingApi.html#AccountingTransactionResponse), changed the properties`transactionLocator`

,`transactionNote`

, and`transactionTime`

to`faTransactionLocator`

,`faTransactionNote`

, and`faTransactionTime`

, respectively.On

[LedgerAccountLineItem](https://docs.socotra.com/api/accounting/accountingApi.html#LedgerAccountLineItem), changed the properties`txnLocator`

,`txnNote`

,`entryType`

, and`txnTime`

to`faTransactionLocator`

,`faTransactionNote`

,`accountingType`

, and`faTransactionTime`

respectively.

## March 27, 2024[](https://docs.socotra.com#march-27-2024)

### Policy Service[](https://docs.socotra.com#policy-service)

Updated the operation of policy transactions (policy change, renewal, etc.) to allow manipulation of the actual segment to be created in addition to operating only on the change instructions that describe how to do the transformation. This will better support our upcoming

*Constraint Tables*feature, and will allow for more flexibility when working with transactions. Details on usage will follow.Added endpoints:

Removed

`productName`

from[QuoteUpdateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteUpdateRequest)Added

`initialized`

to the allowed values for the[PolicyTransactionResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#PolicyTransactionResponse)`state`

property.On

[ElementResponse](https://docs.socotra.com/api/quotes/quotesApi.html#ElementResponse), marked`staticLocator`

and`rootLocator`

as optional.

### Billing Service[](https://docs.socotra.com#billing-service)

Added endpoints:

`fetchLedgerCashAccount`


On

[InstallmentSettings](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentSettings)and[InstallmentPreferences](https://docs.socotra.com/api/quotes/quotesApi.html#InstallmentPreferences), changed the property`explicitAnchorDate`

to`anchorTime`

On

[InstallmentPreferences](https://docs.socotra.com/api/quotes/quotesApi.html#InstallmentPreferences), added properties`anchorTime`

,`dayOfWeek`

, and`weekOfMonth`

On

[AccountingTransactionResponse](https://docs.socotra.com/api/accounting/accountingApi.html#AccountingTransactionResponse), changed the properties`transactionLocator`

,`transactionNote`

, and`transactionTime`

to`faTransactionLocator`

,`faTransactionNote`

, and`faTransactionTime`

, respectively.On

[Installment](https://docs.socotra.com/api/billing/installmentsApi.html#Installment), added the properties`reversalOfInstallmentLocator`

and`reversedByTransactionLocator`


### Platform[](https://docs.socotra.com#platform)

Changed

[Fetch Search Results](https://docs.socotra.com/api/search/searchApi.html#fetchSearchResults)to use method`POST`

instead of`GET`

On

[ResourceGroupCreateRequest](https://docs.socotra.com/api/resources/resourceServiceApi.html#ResourceGroupCreateRequest), the`selectionStartTime`

property is now properly marked as`required`

On

[ProductRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ProductRef), added the property`defaultShortfallTolerancePlan`

Changed the name of the

`ResourceGroup`

entity to[ResourceGroupResponse](https://docs.socotra.com/api/resources/resourceServiceApi.html#ResourceGroupResponse)

### Configuration[](https://docs.socotra.com#configuration)

Added the entities

`1PropertyTypeInfo`

,[ReversalTypeRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ReversalTypeRef), and[ShortfallTolerancePlanRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ShortfallTolerancePlanRef)On

[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef), added the properties`defaultShortfallTolerancePlan`

,`shortfallTolerancePlans`

and`reversalTypes`


## March 20, 2024[](https://docs.socotra.com#march-20-2024)

### New Endpoints[](https://docs.socotra.com#new-endpoints)

### Path Change[](https://docs.socotra.com#path-change)

The [Fetch All Holds for an Account](https://docs.socotra.com/api/billing/holdsApi.html#fetchAllHoldsForAnAccount) endpoint has changed its path:

*from* `/billing/{tenantLocator}/holds/{accountLocator}/list`


*to* `/billing/{tenantLocator}/holds/accounts/{accountLocator}/list`


### Constraint Tables[](https://docs.socotra.com#constraint-tables)

Note

*Constraint Tables* are part of an upcoming feature to facilitate UI development and validation. This feature is not yet ready for use.

These endpoints have been added:

### Other Changes[](https://docs.socotra.com#id19)

Added the properties

`dayOfWeek`

,`explicitAnchorDate`

, and`weekOfMonth`

to[InstallmentSettings](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentSettings)Added the property

`constraintTables`

to[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef)Added the properties

`constraint`

and`propertyScopes`

to[PropertyRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#PropertyRef)Added the property

`graceStartedAt`

to[DelinquencyResponse](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencyResponse), and renamed`state`

to`delinquencyState`

Renamed the property

`state`

on[DisbursementResponse](https://docs.socotra.com/api/billing/disbursementsApi.html#DisbursementResponse)to`disbursementState`

Renamed the property

`state`

on[PaymentResponse](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentResponse)to`paymentState`

Removed the

`POST /billing/{tenantLocator}/invoices/{locator}/delinquencies`

endpoint

## March 13, 2024[](https://docs.socotra.com#march-13-2024)

### Credit Distributions[](https://docs.socotra.com#credit-distributions)

Added these endpoints:

Added these entities:

### Billing Holds[](https://docs.socotra.com#billing-holds)

Added these endpoints:

Added these entities:

### Billing Triggers[](https://docs.socotra.com#id20)

Billing triggers (either on `accepted`

or on `issued`

) are moving from billing plans to quotes and policies themselves.

Added the

`updatePolicyBillingTrigger`

endpoint which uses a`BillingTriggerUpdateRequest`

.Added the

`billingTrigger`

property to[QuoteCreateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteCreateRequest),[QuoteUpdateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteUpdateRequest),[QuoteResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteResponse),[PolicyResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicyResponse), and[PolicyTransactionResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#PolicyTransactionResponse).Removed

`billingTrigger`

from[BillingSettings](https://docs.socotra.com/api/billing/installmentLatticesApi.html#BillingSettings)and[BillingPreferences](https://docs.socotra.com/api/quotes/quotesApi.html#BillingPreferences).

### Search[](https://docs.socotra.com#id21)

Changed the

`searchType`

on[SearchRequest](https://docs.socotra.com/api/search/searchApi.html#SearchRequest)to be called`searchEntityType`

.Removed the

`fetchSearchConfiguration`

endpoint along with the`EntitySearchConfiguration`

,`SearchConfiguration`

, and`SearchSummaryResponse`

endpoints.Removed the

`searchSummary`

response from[SearchResultResponse](https://docs.socotra.com/api/search/searchApi.html#SearchResultResponse)

### Other Changes[](https://docs.socotra.com#id22)

Changed the type of the

`removeSources`

and`removeTargets`

properties of[PaymentUpdateRequest](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentUpdateRequest)and[DisbursementUpdateRequest](https://docs.socotra.com/api/billing/disbursementsApi.html#DisbursementUpdateRequest)from locator[] to[CreditItem](https://docs.socotra.com/api/billing/paymentsApi.html#CreditItem)[].Removed the properties

`webhookLocator`

and`tenantLocator`

from[DivertedEventResponse](https://docs.socotra.com/api/events/divertedEventsApi.html#DivertedEventResponse).

## March 6, 2024[](https://docs.socotra.com#march-6-2024)

### Static Data[](https://docs.socotra.com#id23)

Added a feature to associate “static” data with Quotes and Policies. This is data that lives outside the existing extension data for these entities, and is managed outside of policy transactions. It currently doesn’t require configuration but is otherwise structured like normal extension data.

New endpoints:

Also added the property `static`

to [QuoteResponse](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteResponse), [QuoteCreateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteCreateRequest), [PolicyResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicyResponse), and [PolicySnapshotResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicySnapshotResponse)

Note

The `POST`

versions of the above endpoints differ from `PUT`

in that they will fail if there is already static data on the entity at the time of the request.

### Search[](https://docs.socotra.com#id24)

Integrated the new Socotra Insurance Suite search service.

New endpoints:

`fetchSearchConfiguration`


New entities:

`SearchSummaryResponse`

`SearchConfiguration`

`EntitySearchConfiguration`


### Webhook Failure Handling[](https://docs.socotra.com#webhook-failure-handling)

Functionality to handle failed webhook events has been added.

New endpoints:

New entities:

Other changes:

Added the

`failureHandling`

property to[CreateWebhookRequest](https://docs.socotra.com/api/configurationAndDevelopment/webhooksApi.html#CreateWebhookRequest)and[WebhookResponse](https://docs.socotra.com/api/configurationAndDevelopment/webhooksApi.html#WebhookResponse)Added

`removeFailureHandling`

to[UpdateWebhookRequest](https://docs.socotra.com/api/configurationAndDevelopment/webhooksApi.html#UpdateWebhookRequest)

### Passwords[](https://docs.socotra.com#passwords)

Added endpoint

[Reset User Password](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#resetUserPassword)Added the optional

`temporaryPassword`

property to[UserCreateRequest](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#UserCreateRequest),[UserUpdateRequest](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#UserUpdateRequest), and[UserResponse](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#UserResponse)

### Other Changes[](https://docs.socotra.com#id25)

Added endpoint

[Fetch Affected Transactions](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchAffectedTransactions)to find which transactions have been affected by a transaction, such as those that were reversed and/or reapplied as a result of an out-of-sequence transaction. Also added[AffectedTransaction](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#AffectedTransaction)for the response.Added the

`transactionLocator`

property to[DelinquencyReference](https://docs.socotra.com/api/billing/delinquencyApi.html#DelinquencyReference)Changed the name of the

`completedTime`

property of[InstallmentJobData](https://docs.socotra.com/api/configurationAndDevelopment/jobsApi.html#InstallmentJobData)to`completedAt`

Added the properties

`referenceDocumentLocator`

,`segmentLocator`

, and`termLocator`

to[DocumentInstanceResponse](https://docs.socotra.com/api/documents/documentsApi.html#DocumentInstanceResponse)

## February 28, 2024[](https://docs.socotra.com#february-28-2024)

### Disbursements[](https://docs.socotra.com#disbursements)

Added a new Disbursements controller, including endpoints:

Added entities:

Added configuration for:

### Other Changes[](https://docs.socotra.com#id26)

Added a new endpoint to copy a quote:

[Copy Quote](https://docs.socotra.com/api/quotes/quotesApi.html#copyQuote)Added a new endpoint to fetch the “local stack” of issued transactions for a policy:

[Fetch Issued Transactions](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#fetchIssuedTransactions)The

[PaymentCreateRequest](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentCreateRequest)and[PaymentUpdateRequest](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentUpdateRequest)entities have added properties`type`

,`currency`

,`addTargets`

, and`removeTargets`

, but has removed`targetLocator`

,`name`

, and`targetType`

.Added the

[Fetch Policy Snapshot](https://docs.socotra.com/api/policyManagement/policiesApi.html#fetchPolicySnapshot)endpoint along with[PolicySnapshotResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#PolicySnapshotResponse)and[TransactionSnapshotResponse](https://docs.socotra.com/api/policyManagement/policiesApi.html#TransactionSnapshotResponse)entities.Added the

`issuedTime`

peroperty to[PolicyTransactionResponse](https://docs.socotra.com/api/policyManagement/policyTransactionsApi.html#PolicyTransactionResponse)Added the

`tag`

property to[extenstion data properties](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#PropertyRef)in configuration.Changed the

`CreditResponse`

entity to[PaymentResponse](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentResponse).Removed the Parameters

`date`

,`byStaticName`

, and`key`

from the[Fetch Lookup Table In Zip Format](https://docs.socotra.com/api/resources/tablesApi.html#fetchLookupTableInZipFormat)endpoint.Added

`currency`

properties to the entities[PaymentCreateRequest](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentCreateRequest),[PaymentUpdateRequest](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentUpdateRequest),[LedgerAccountResponse](https://docs.socotra.com/api/accounting/accountingApi.html#LedgerAccountResponse), and[AccountingTransactionResponse](https://docs.socotra.com/api/accounting/accountingApi.html#AccountingTransactionResponse).[Installment](https://docs.socotra.com/api/billing/installmentsApi.html#Installment)now has a`reversalOfTransactionLocator`

property, but`installmentState`

and`amount`

have been removed.

## February 23, 2024[](https://docs.socotra.com#february-23-2024)

Marked the

`baseLapseOn`

and`lapseConflictHandling`

properties of the configuration item[DelinquencyPlanRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#DelinquencyPlanRef)as`deprecated`

. These will be removed in an upcoming release.

## February 21, 2024[](https://docs.socotra.com#february-21-2024)

Changed the name of the

`CreditResponse`

entity to[PaymentResponse](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentResponse)Added the

[Fetch Table Record](https://docs.socotra.com/api/resources/tablesApi.html#fetchTableRecord)endpointAdded the

[payments](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#PaymentRef)and[disbursements](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#DisbursementRef)properties to[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef)

## February 8, 2024[](https://docs.socotra.com#february-8-2024)

### Changed Endpoints[](https://docs.socotra.com#changed-endpoints)

[Add Elements To Quote](https://docs.socotra.com/api/quotes/quotesApi.html#addElementsToQuote)has changed the type of its`elements`

property to[ElementCreateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#ElementCreateRequest)[][Update Account Replace Data](https://docs.socotra.com/api/accounts/accountsApi.html#updateAccountReplaceData)has changed its request type to[AccountUpdateReplaceDataRequest](https://docs.socotra.com/api/accounts/accountsApi.html#AccountUpdateReplaceDataRequest)[Update User](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#updateUser)has changed its request type to[UserUpdateRequest](https://docs.socotra.com/api/businessAccounts/userManagementApi.html#UserUpdateRequest)

### Changed Entities[](https://docs.socotra.com#changed-entities)

[QuoteCreateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#QuoteCreateRequest)has changed the type of its`elements`

property to[ElementCreateRequest](https://docs.socotra.com/api/quotes/quotesApi.html#ElementCreateRequest)[]

## February 6, 2024[](https://docs.socotra.com#february-6-2024)

### Added Endpoints[](https://docs.socotra.com#added-endpoints)

`fetchInvoiceJobDataForQuotes`

`fetchInvoiceJobDataForPolicies`


### Removed Endpoints[](https://docs.socotra.com#removed-endpoints)

`issueNextInvoiceForAccount`

`fetchLedgerAccountLineItems`


### Added Entities[](https://docs.socotra.com#added-entities)

`InvoiceGenerationJob`


### Changed Entities[](https://docs.socotra.com#id27)

[PaymentResponse](https://docs.socotra.com/api/billing/paymentsApi.html#PaymentResponse)has new property`currency`

[InstallmentItem](https://docs.socotra.com/api/billing/installmentsApi.html#InstallmentItem)has property`staticElementLocator`

renamed to`staticElementLocator`

[InvoiceItemResponse](https://docs.socotra.com/api/billing/invoicesApi.html#InvoiceItemResponse)has the types of properties`chargeCategory`

and`chargeType`

both changed to`string`

[Installment](https://docs.socotra.com/api/billing/installmentsApi.html#Installment)has these properties renamed:`generateDate`

=>`generateTime`

`dueDate`

=>`dueTime`

`installmentStartDate`

=>`installmentStartTime`

`installmentEndDate`

=>`installmentEndTime`


[InstallmentLatticeFrame](https://docs.socotra.com/api/billing/installmentLatticesApi.html#InstallmentLatticeFrame)has these properties renamed:`generationDate`

=>`generateTime`

`dueDate`

=>`dueTime`

`installmentStart`

=>`installmentStartTime`

`installmentEnd`

=>`installmentEndTime`

`coverageStart`

=>`coverageStartTime`

`coverageEnd`

=>`coverageEndTime`


[ConfigurationRef](https://docs.socotra.com/api/configurationAndDevelopment/deploymentsApi.html#ConfigurationRef)has removed property`defaults`
