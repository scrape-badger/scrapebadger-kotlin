
# BraveSearchResponse

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **query** | **kotlin.String** |  |  |
| **country** | **kotlin.String** |  |  |
| **uiLanguage** | **kotlin.String** |  |  |
| **safeSearch** | **kotlin.String** |  |  |
| **resultCount** | **kotlin.Int** |  |  |
| **results** | [**kotlin.collections.List&lt;BraveResult&gt;**](BraveResult.md) |  |  |
| **queryInfo** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | How Brave read the query (original and altered query, spellcheck, related queries, operators, safesearch) and the &#x60;applied_preferences&#x60;. |  |
| **sourceUrl** | **kotlin.String** | The Brave Search results page for the same request. |  |
| **fetchedAt** | **kotlin.String** |  |  |
| **fetchedUtc** | [**java.math.BigDecimal**](java.math.BigDecimal.md) |  |  |
| **page** | **kotlin.Int** |  |  |
| **hasNext** | **kotlin.Boolean** |  |  |
| **nextPage** | [**NextPage**](NextPage.md) |  |  [optional] |
| **faq** | **kotlin.collections.List&lt;kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;?&gt;** |  |  [optional] |
| **discussions** | [**kotlin.collections.List&lt;BraveResult&gt;**](BraveResult.md) |  |  [optional] |
| **videos** | [**kotlin.collections.List&lt;BraveResult&gt;**](BraveResult.md) |  |  [optional] |
| **news** | [**kotlin.collections.List&lt;BraveResult&gt;**](BraveResult.md) |  |  [optional] |
| **images** | [**kotlin.collections.List&lt;BraveResult&gt;**](BraveResult.md) |  |  [optional] |
| **relatedSearches** | **kotlin.collections.List&lt;kotlin.collections.Map&lt;kotlin.String, kotlin.String&gt;&gt;** |  |  [optional] |
| **richBlocks** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |



