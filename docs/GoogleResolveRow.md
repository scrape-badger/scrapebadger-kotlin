
# GoogleResolveRow

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **link** | **kotlin.String** | On a resolved row: the result&#39;s own URL. On any other row: the &#x60;link&#x60; that was sent, if any. |  [optional] |
| **linkToken** | **kotlin.String** | Absent on a resolved row. On a row that is not ready: the token to send next time. It can differ from the one sent, so keep the latest. On a failed row: the token that was sent. |  [optional] |
| **retryAfterSeconds** | **kotlin.Long** | Set on a row that is not ready: how many seconds to wait before sending its &#x60;link_token&#x60; again. At least 1. |  [optional] |
| **error** | **kotlin.String** | Set on a failed row: why the link will not resolve. Do not send this &#x60;link_token&#x60; again. |  [optional] |



