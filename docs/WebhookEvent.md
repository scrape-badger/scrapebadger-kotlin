
# WebhookEvent

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **event** | [**inline**](#Event) |  |  |
| **requestId** | **kotlin.String** |  |  |
| **batchId** | **kotlin.String** | Set for an item of &#x60;POST /v1/batch&#x60;. |  |
| **status** | **kotlin.Long** | The call&#39;s own HTTP status. |  |
| **headers** | **kotlin.collections.Map&lt;kotlin.String, kotlin.String&gt;** | The call&#39;s kept response headers, lower-case (content-type, x-credits-used, x-request-duration-ms). |  |
| **resultUrl** | **kotlin.String** |  |  |
| **resultExpiresAt** | **kotlin.Long** | Unix time. |  |
| **bodySize** | **kotlin.Long** |  |  |
| **body** | [**kotlin.Any**](.md) | The call&#39;s body: parsed JSON for a JSON response, else text; null when omitted. |  |
| **attempt** | **kotlin.Long** |  |  |
| **sentAt** | **kotlin.Long** | Unix time of this attempt. |  |
| **bodyOmitted** | **kotlin.Boolean** | Present (true) when the body was over 1 MB: fetch &#x60;result_url&#x60;. |  [optional] |


<a id="Event"></a>
## Enum: event
| Name | Value |
| ---- | ----- |
| event | request.completed |



