
# WebPresetSettings

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **engine** | [**inline**](#Engine) | http is a plain request; browser renders the page. |  |
| **proxyTier** | [**inline**](#ProxyTier) | Proxy tier. |  |
| **country** | **kotlin.String** | ISO 3166-1 alpha-2 proxy country, or null when any works. |  |
| **antiBot** | **kotlin.Boolean** | Whether anti-bot bypass is on. |  |
| **credits** | **kotlin.Long** | What a plain request with these settings usually costs. |  |


<a id="Engine"></a>
## Enum: engine
| Name | Value |
| ---- | ----- |
| engine | auto, http, browser |


<a id="ProxyTier"></a>
## Enum: proxy_tier
| Name | Value |
| ---- | ----- |
| proxyTier | simple, premium, ultra |



