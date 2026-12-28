
# AsyncCallbackStatus

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **requestId** | **kotlin.String** |  |  |
| **state** | [**inline**](#State) | &#x60;pending&#x60;: the call is still running. &#x60;delivering&#x60;: an attempt is under way or the next retry is due at &#x60;next_attempt_at&#x60;. &#x60;delivered&#x60;: the endpoint answered 2xx. &#x60;failed&#x60;: every attempt failed, a final status (not 408/429/5xx) came back, or a gateway restart interrupted the delivery (&#x60;last_error&#x60; \&quot;interrupted (gateway restart)\&quot;). |  |
| **attempts** | **kotlin.Long** |  |  |
| **callbackHost** | **kotlin.String** | Host of the callback URL only (never its path or query). |  |
| **lastStatus** | **kotlin.Long** | HTTP status of the last attempt. |  [optional] |
| **lastError** | **kotlin.String** | Short error class of the last attempt, e.g. &#x60;HTTP 503&#x60;, &#x60;timeout&#x60;. |  [optional] |
| **nextAttemptAt** | **kotlin.Long** | Unix time of the next retry. |  [optional] |
| **deliveredAt** | **kotlin.Long** | Unix time. |  [optional] |


<a id="State"></a>
## Enum: state
| Name | Value |
| ---- | ----- |
| state | pending, delivering, delivered, failed |



