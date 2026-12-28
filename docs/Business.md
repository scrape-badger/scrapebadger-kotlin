
# Business

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.String** | Trustpilot business unit id. |  |
| **name** | **kotlin.String** |  |  |
| **domain** | **kotlin.String** | The name to pass to the other endpoints. |  |
| **trustpilotUrl** | **kotlin.String** |  |  |
| **reviewCount** | **kotlin.Long** |  |  |
| **categories** | [**kotlin.collections.List&lt;Category&gt;**](Category.md) |  |  |
| **categoryPath** | [**kotlin.collections.List&lt;CategoryLevel&gt;**](CategoryLevel.md) | The primary category&#39;s path, top level first. |  |
| **isClaimed** | **kotlin.Boolean** |  |  |
| **isClosed** | **kotlin.Boolean** |  |  |
| **isTemporarilyClosed** | **kotlin.Boolean** |  |  |
| **isCollectingReviews** | **kotlin.Boolean** |  |  |
| **verification** | [**Verification**](Verification.md) |  |  |
| **contact** | [**Contact**](Contact.md) |  |  |
| **websiteUrl** | **kotlin.String** |  |  [optional] |
| **logoUrl** | **kotlin.String** |  |  [optional] |
| **trustScore** | **kotlin.Double** | TrustScore, 1.0-5.0. |  [optional] |
| **stars** | **kotlin.Double** | Star rating shown, in half stars. |  [optional] |
| **reviewCountLast12Months** | **kotlin.Long** |  |  [optional] |
| **ratingDistribution** | [**RatingDistribution**](RatingDistribution.md) |  |  [optional] |
| **countryCode** | **kotlin.String** |  |  [optional] |
| **claimedAt** | **kotlin.String** |  |  [optional] |
| **replyBehavior** | [**ReplyBehavior**](ReplyBehavior.md) |  |  [optional] |



