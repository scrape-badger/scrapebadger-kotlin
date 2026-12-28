
# AutoScout24ListingDetail

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.String** |  |  |
| **title** | **kotlin.String** |  |  |
| **url** | **kotlin.String** |  |  |
| **description** | **kotlin.String** |  |  [optional] |
| **descriptionHtml** | **kotlin.String** |  |  [optional] |
| **status** | **kotlin.String** |  |  [optional] |
| **currency** | **kotlin.String** |  |  [optional] |
| **price** | **kotlin.Double** |  |  [optional] |
| **priceFormatted** | **kotlin.String** |  |  [optional] |
| **netPrice** | **kotlin.Double** |  |  [optional] |
| **vatRate** | **kotlin.Double** |  |  [optional] |
| **isVatDeductible** | **kotlin.Boolean** |  |  [optional] |
| **isNegotiable** | **kotlin.Boolean** |  |  [optional] |
| **isPriceOnRequest** | **kotlin.Boolean** |  |  [optional] |
| **isFinalPrice** | **kotlin.Boolean** |  |  [optional] |
| **medianPrice** | **kotlin.Double** |  |  [optional] |
| **priceEvaluation** | **kotlin.Long** |  |  [optional] |
| **priceDetails** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **prices** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **superDeal** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **make** | **kotlin.String** |  |  [optional] |
| **model** | **kotlin.String** |  |  [optional] |
| **variant** | **kotlin.String** |  |  [optional] |
| **version** | **kotlin.String** |  |  [optional] |
| **mileageKm** | **kotlin.Long** |  |  [optional] |
| **firstRegistration** | **kotlin.String** | Month precision, YYYY-MM; no invented day or timestamp. |  [optional] |
| **registrationYear** | **kotlin.Long** |  |  [optional] |
| **registrationMonth** | **kotlin.Long** |  |  [optional] |
| **powerKw** | **kotlin.Double** |  |  [optional] |
| **powerHp** | **kotlin.Double** |  |  [optional] |
| **displacementCc** | **kotlin.Long** |  |  [optional] |
| **transmission** | **kotlin.String** |  |  [optional] |
| **bodyType** | **kotlin.String** |  |  [optional] |
| **fuel** | **kotlin.String** |  |  [optional] |
| **fuelType** | **kotlin.String** |  |  [optional] |
| **seats** | **kotlin.Long** |  |  [optional] |
| **doors** | **kotlin.Long** |  |  [optional] |
| **vehicle** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Complete useful native specifications, including rawData, energy and history. |  [optional] |
| **equipment** | **kotlin.collections.Map&lt;kotlin.String, kotlin.collections.List&lt;kotlin.Any&gt;&gt;** |  |  [optional] |
| **images** | **kotlin.collections.List&lt;kotlin.String&gt;** |  |  [optional] |
| **headerImage** | **kotlin.String** |  |  [optional] |
| **imageAltText** | **kotlin.String** |  |  [optional] |
| **isCoverImagePlaceholder** | **kotlin.Boolean** |  |  [optional] |
| **coverImageAttractiveness** | **kotlin.Double** |  |  [optional] |
| **youtubeLink** | **kotlin.String** |  |  [optional] |
| **twinnerUrl** | **kotlin.String** |  |  [optional] |
| **has360View** | **kotlin.Boolean** |  |  [optional] |
| **threeSixty** | [**kotlin.Any**](.md) |  |  [optional] |
| **vehicleReport** | [**kotlin.Any**](.md) |  |  [optional] |
| **partnerIntegrations** | **kotlin.collections.List&lt;kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;&gt;** |  |  [optional] |
| **seller** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **location** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **ratings** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **rating** | **kotlin.Double** |  |  [optional] |
| **ratingCount** | **kotlin.Long** |  |  [optional] |
| **recommendPercentage** | **kotlin.Double** |  |  [optional] |
| **whatsappNumber** | **kotlin.String** |  |  [optional] |
| **identifier** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **articleType** | **kotlin.String** |  |  [optional] |
| **vehicleType** | **kotlin.String** |  |  [optional] |
| **isNew** | **kotlin.Boolean** |  |  [optional] |
| **isDeliverable** | **kotlin.Boolean** |  |  [optional] |
| **availability** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **availableAt** | **kotlin.String** |  |  [optional] |
| **availableUtc** | **kotlin.Double** |  |  [optional] |
| **createdAt** | **kotlin.String** |  |  [optional] |
| **createdUtc** | **kotlin.Double** |  |  [optional] |
| **leasingDetails** | [**kotlin.Any**](.md) |  |  [optional] |
| **warranty** | [**kotlin.Any**](.md) |  |  [optional] |
| **hasWarranty** | **kotlin.Boolean** |  |  [optional] |
| **financingFlags** | [**kotlin.Any**](.md) |  |  [optional] |
| **financingAndInsurance** | [**kotlin.Any**](.md) | Summary of the financing, insurance and leasing offers shown on the listing (no tracking links). |  [optional] |
| **onlinePurchase** | [**kotlin.Any**](.md) | Online-purchase (smyle) details; null for ordinary dealer listings. |  [optional] |
| **seals** | [**kotlin.collections.List&lt;kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **specialConditions** | [**kotlin.collections.List&lt;kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **searchResultType** | **kotlin.String** |  |  [optional] |
| **adTier** | **kotlin.String** |  |  [optional] |
| **appliedAdTier** | **kotlin.String** |  |  [optional] |
| **hasPremiumListingTreatment** | **kotlin.Boolean** |  |  [optional] |
| **isTrending** | **kotlin.Boolean** |  |  [optional] |
| **isListingBoost** | **kotlin.Boolean** |  |  [optional] |
| **statistics** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |
| **interactionStatistics** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) |  |  [optional] |



