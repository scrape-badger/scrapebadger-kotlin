
# VintedItemDetail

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
| **description** | **kotlin.String** |  |  [optional] |
| **catalogId** | **kotlin.Long** |  |  [optional] |
| **color1** | **kotlin.String** |  |  [optional] |
| **color2** | **kotlin.String** |  |  [optional] |
| **packageSizeId** | **kotlin.Long** |  |  [optional] |
| **isFavourite** | **kotlin.Boolean** |  |  [optional] |
| **canBuy** | **kotlin.Boolean** |  |  [optional] |
| **canBundle** | **kotlin.Boolean** |  |  [optional] |
| **canReserve** | **kotlin.Boolean** |  |  [optional] |
| **instantBuy** | **kotlin.Boolean** |  |  [optional] |
| **isHidden** | **kotlin.Boolean** |  |  [optional] |
| **isReserved** | **kotlin.Boolean** |  |  [optional] |
| **isClosed** | **kotlin.Boolean** |  |  [optional] |
| **seller** | [**VintedSellerSummary**](VintedSellerSummary.md) |  |  [optional] |
| **sizeId** | **kotlin.Long** |  |  [optional] |
| **statusId** | **kotlin.Long** |  |  [optional] |
| **brandId** | **kotlin.Long** |  |  [optional] |
| **category** | **kotlin.collections.List&lt;kotlin.String&gt;** |  |  [optional] |
| **uploadDate** | **kotlin.String** | Vinted&#39;s own &#39;listed&#39; wording, localised and relative (&#39;9 uur geleden&#39;, &#39;Il y a 2 heures&#39;). Some markets render it with no number at all (&#39;godziny&#39;), so it cannot be parsed into a date -- use uploaded_at. |  [optional] |
| **uploadedAt** | **kotlin.String** | Approximate absolute upload time, ISO 8601 UTC (e.g. &#39;2026-09-23T11:28:44Z&#39;), derived from the earliest photo Vinted timestamps, since the listing itself carries no creation time. It is approximate in both directions: replacing a photo after listing moves it later, and a photo uploaded before publishing can predate the listing by about 30 minutes. Null when Vinted stamps no photo. Item detail only -- search and image search responses carry no photo timestamps. |  [optional] |



