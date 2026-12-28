
# VintedItemSummary

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.Long** |  |  |
| **title** | **kotlin.String** |  |  |
| **price** | [**VintedPrice**](VintedPrice.md) |  |  |
| **url** | **kotlin.String** |  |  |
| **brandTitle** | **kotlin.String** |  |  [optional] |
| **displayTitle** | **kotlin.String** |  |  [optional] |
| **displaySubtitle** | **kotlin.String** |  |  [optional] |
| **sizeTitle** | **kotlin.String** |  |  [optional] |
| **status** | **kotlin.String** |  |  [optional] |
| **path** | **kotlin.String** |  |  [optional] |
| **isVisible** | **kotlin.Boolean** |  |  [optional] |
| **promoted** | **kotlin.Boolean** |  |  [optional] |
| **favouriteCount** | **kotlin.Long** |  |  [optional] |
| **viewCount** | **kotlin.Long** |  |  [optional] |
| **serviceFee** | **kotlin.String** |  |  [optional] |
| **totalItemPrice** | **kotlin.String** |  |  [optional] |
| **contentSource** | **kotlin.String** |  |  [optional] |
| **sellerCountryCode** | **kotlin.String** | Physical country of the seller, ISO-2 upper-case. Populated only when a search requests seller-country enrichment via the seller_country filter. |  [optional] |
| **similarityScore** | **kotlin.Double** | Visual similarity to the query image, on Vinted&#39;s own scale, which has no fixed range and can change without notice. Use it only to rank items within the same response, never against a fixed threshold or across responses. Set only by search_by_image, and only when Vinted ranks the call; null otherwise, which says nothing about the item. |  [optional] |
| **user** | [**VintedUserSummary**](VintedUserSummary.md) |  |  [optional] |
| **photo** | [**VintedPhoto**](VintedPhoto.md) |  |  [optional] |
| **photos** | [**kotlin.collections.List&lt;VintedPhoto&gt;**](VintedPhoto.md) |  |  [optional] |



