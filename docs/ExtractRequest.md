
# ExtractRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | **kotlin.String** | The page to fetch. |  |
| **waitFor** | **kotlin.String** | CSS selector to wait for before capturing (browser render). |  [optional] |
| **country** | **kotlin.String** | Proxy exit country (ISO code). |  [optional] |
| **proxyTier** | [**inline**](#ProxyTier) | Proxy pool: simple, premium or ultra. |  [optional] |
| **extractRules** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Field -&gt; CSS/XPath selector, e.g. {\&quot;title\&quot;: \&quot;h1\&quot;, \&quot;links\&quot;: {\&quot;selector\&quot;: \&quot;a::attr(href)\&quot;, \&quot;all\&quot;: true}}. A selector starting with \&quot;/\&quot; or \&quot;(\&quot; is XPath. |  [optional] |
| **aiExtractRules** | **kotlin.collections.Map&lt;kotlin.String, kotlin.String&gt;** | Field -&gt; description for the AI, e.g. {\&quot;price\&quot;: \&quot;product price\&quot;}. |  [optional] |
| **aiQuery** | **kotlin.String** | Freeform question about the page. |  [optional] |
| **renderJs** | **kotlin.Boolean** | Render the page in a browser first. |  [optional] |


<a id="ProxyTier"></a>
## Enum: proxy_tier
| Name | Value |
| ---- | ----- |
| proxyTier | simple, premium, ultra |



