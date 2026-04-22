# Events API[](https://docs.socotra.com#events-api)

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Events for an API Request](https://docs.socotra.com/api/events/eventsApi.html#fetchEventsForARequest)[Fetch Multiple Events](https://docs.socotra.com/api/events/eventsApi.html#fetchMultipleEvents)[Fetch Scheduled Policy Events](https://docs.socotra.com/api/events/eventsApi.html#fetchScheduledPolicyEvents)[Resume Failed Scheduled Event](https://docs.socotra.com/api/events/eventsApi.html#resumeFailedScheduledEvent)[Fetch Failed Scheduled Tenant Events](https://docs.socotra.com/api/events/eventsApi.html#fetchFailedScheduledTenantEvents)[Fetch Failed Scheduled Policy Events](https://docs.socotra.com/api/events/eventsApi.html#fetchFailedScheduledPolicyEvents)[Fetch Failed Scheduled Events By Failed Job State](https://docs.socotra.com/api/events/eventsApi.html#fetchFailedScheduledEventsByFailedJobState)[Fetch Failed Scheduled Events](https://docs.socotra.com/api/events/eventsApi.html#fetchFailedScheduledEvents)[Delete Failed Scheduled Event](https://docs.socotra.com/api/events/eventsApi.html#deleteFailedScheduledEvent)## Fetch[](https://docs.socotra.com#fetch)

`GET /event/{tenantLocator}/events/request/{locator}`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| locator | path | string | required |

`GET /event/{tenantLocator}/events/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| startTimestamp | query | datetime? | optional |
| endTimestamp | query | datetime? | optional |
| type | query | string? | optional |
| pageSize | query | int? | optional |
| pagingToken | query | string? | optional |

requiredlocator stringuserLocator uuidrequestId string

Identifier of the transaction request that triggered the eventtimestamp datetimetype stringdata map<string,object>

`GET /event/{tenantLocator}/events/schedules/policy/{policyLocator}`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| policyLocator | path | string | required |

requiredpolicyLocator stringtransactionLocator stringtriggerState Enum BLOCKED | COMPLETE | ERROR | NONE | NORMAL | PAUSEDcustomEventId stringoptionalnextEventTime datetime?

`POST /event/{tenantLocator}/events/schedules/failed/resume`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |

`GET /event/{tenantLocator}/events/schedules/tenant/failed/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| offset | query | int? | optional |
| count | query | int? | optional |

`GET /event/{tenantLocator}/events/schedules/policy/{policyLocator}/failed/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| policyLocator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |

`GET /event/{tenantLocator}/events/schedules/failed/{failedJobState}/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| failedJobState | path | Enum queued | quit | required |
| offset | query | int? | optional |
| count | query | int? | optional |

`GET /event/{tenantLocator}/events/schedules/failed/list`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| offset | query | int? | optional |
| count | query | int? | optional |

`DELETE /event/{tenantLocator}/events/schedules/failed`

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |

requiredtriggerName stringfailedJobState Enum queued | quitfailureCount inttriggerGroup stringupdatedAt datetimecreatedAt datetime

Note

Custom events generated from plugin code will be added to the event stream even if the operation associated with that plugin call has failed.

Note

For events generated from API calls, The `timestamp`

and ordering of events in the event stream are dependent on the *completion time* of the call. It is possible for events from an API call made before another to come after those events from the subsequent API call, if the first call takes longer than the second call to complete.
