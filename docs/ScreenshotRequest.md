
# ScreenshotRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | **kotlin.String** | The page to fetch. |  |
| **waitFor** | **kotlin.String** | CSS selector to wait for before capturing (browser render). |  [optional] |
| **country** | **kotlin.String** | Proxy exit country (ISO code). |  [optional] |
| **proxyTier** | [**inline**](#ProxyTier) | Proxy pool: simple, premium or ultra. |  [optional] |
| **fullPage** | **kotlin.Boolean** | Capture the whole scrollable page instead of the viewport. |  [optional] |
| **width** | **kotlin.Long** | Viewport width in pixels. |  [optional] |
| **height** | **kotlin.Long** | Viewport height in pixels. |  [optional] |


<a id="ProxyTier"></a>
## Enum: proxy_tier
| Name | Value |
| ---- | ----- |
| proxyTier | simple, premium, ultra |



