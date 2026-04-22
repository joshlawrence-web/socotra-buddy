# Diverted Events API[](https://docs.socotra.com#diverted-events-api)

This API Guide describes functionality for handling failed webhook event messages.

## Endpoint Index[](https://docs.socotra.com#endpoint-index)

| Action | Endpoint |
|---|---|
|

[Fetch Multiple Diverted Events](https://docs.socotra.com/api/events/divertedEventsApi.html#fetchMultipleDivertedEvents)[Resend Diverted Event](https://docs.socotra.com/api/events/divertedEventsApi.html#resendDivertedEvent)[Delete Diverted Event](https://docs.socotra.com/api/events/divertedEventsApi.html#deleteDivertedEvent)`GET /event/{tenantLocator}/webhooks/{webhookLocator}/diverted/{eventLocator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| webhookLocator | path | string | required |
| eventLocator | path | string | required |

Security Group:diverted-events Permission:read

`GET /event/{tenantLocator}/webhooks/{webhookLocator}/diverted`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| webhookLocator | path | string | required |
| offset | query | int? | optional |
| count | query | int? | optional |

Security Group:diverted-events Permissions:read,list

requiredeventLocator stringrequestLocator stringfailureMessage stringfailureTimestamp datetimefailureTrigger string

`POST /event/{tenantLocator}/webhooks/{webhookLocator}/diverted/{eventLocator}/resend`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| webhookLocator | path | string | required |
| eventLocator | path | string | required |

Response:object

Security Group:diverted-events Permission:resend

`DELETE /event/{tenantLocator}/webhooks/{webhookLocator}/diverted/{eventLocator}`

Request Parameters:

| Name | Position | Type | Required |
|---|---|---|---|
| tenantLocator | path | uuid | required |
| webhookLocator | path | string | required |
| eventLocator | path | string | required |

Response:object

Security Group:diverted-events Permission:delete

requireddivert booleanremoveAlertEndpoint booleanremoveRetryStrategy booleansuspend booleanaddTriggers string[]removeTriggers string[]

## See Also[](https://docs.socotra.com#see-also)

[Events API](https://docs.socotra.com/eventsApi.html): Events API details, including a list of supported events
