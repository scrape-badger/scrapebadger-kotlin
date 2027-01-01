# GoogleApi

All URIs are relative to *https://scrapebadger.com*

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**googleFlightBookingOptions**](GoogleApi.md#googleFlightBookingOptions) | **GET** /v1/google/flights/booking_options | Flight booking options |
| [**googleGetAnAd**](GoogleApi.md#googleGetAnAd) | **GET** /v1/google/ads/creative | Get an ad |
| [**googleGetAnAdvertiser**](GoogleApi.md#googleGetAnAdvertiser) | **GET** /v1/google/ads/advertiser | Get an advertiser |
| [**googleGetAuthorCitationsPerYearChart**](GoogleApi.md#googleGetAuthorCitationsPerYearChart) | **GET** /v1/google/scholar/author/citation | Get author citations-per-year chart |
| [**googleGetBusinessPosts**](GoogleApi.md#googleGetBusinessPosts) | **GET** /v1/google/maps/posts | Get business posts |
| [**googleGetCitationFormatsForAScholarPaper**](GoogleApi.md#googleGetCitationFormatsForAScholarPaper) | **GET** /v1/google/scholar/cite | Get citation formats for a Scholar paper |
| [**googleGetPlaceDetails**](GoogleApi.md#googleGetPlaceDetails) | **GET** /v1/google/maps/place | Get place details |
| [**googleGetPlacePhotos**](GoogleApi.md#googleGetPlacePhotos) | **GET** /v1/google/maps/photos | Get place photos |
| [**googleGetPlaceReviews**](GoogleApi.md#googleGetPlaceReviews) | **GET** /v1/google/maps/reviews | Get place reviews |
| [**googleGetScholarAuthorProfile**](GoogleApi.md#googleGetScholarAuthorProfile) | **GET** /v1/google/scholar/author | Get Scholar author profile |
| [**googleGetStockIndexQuote**](GoogleApi.md#googleGetStockIndexQuote) | **GET** /v1/google/finance/quote | Get stock/index quote |
| [**googleGoogleAiModeSearch**](GoogleApi.md#googleGoogleAiModeSearch) | **GET** /v1/google/ai-mode/search | Google AI Mode search |
| [**googleGoogleAiOverviewInlineSerpBlock**](GoogleApi.md#googleGoogleAiOverviewInlineSerpBlock) | **GET** /v1/google/ai-overview | Google AI Overview (inline SERP block) |
| [**googleGoogleFlightsCalendarCheapestFarePerDate**](GoogleApi.md#googleGoogleFlightsCalendarCheapestFarePerDate) | **GET** /v1/google/flights/calendar | Google Flights calendar — cheapest fare per date |
| [**googleGoogleFlightsSearch**](GoogleApi.md#googleGoogleFlightsSearch) | **GET** /v1/google/flights/search | Google Flights search |
| [**googleGoogleLensVisualSearch**](GoogleApi.md#googleGoogleLensVisualSearch) | **GET** /v1/google/lens/search | Google Lens visual search |
| [**googleGoogleLightWebSearch**](GoogleApi.md#googleGoogleLightWebSearch) | **GET** /v1/google/light/search | Google Light web search |
| [**googleGoogleScraperHealthCheck**](GoogleApi.md#googleGoogleScraperHealthCheck) | **GET** /v1/google/health | Google scraper health check |
| [**googleGoogleScraperHealthCheckHead**](GoogleApi.md#googleGoogleScraperHealthCheckHead) | **HEAD** /v1/google/health | Google scraper health check |
| [**googleGoogleSearchSuggestions**](GoogleApi.md#googleGoogleSearchSuggestions) | **GET** /v1/google/autocomplete | Google search suggestions |
| [**googleGoogleShortsSearch**](GoogleApi.md#googleGoogleShortsSearch) | **GET** /v1/google/shorts/search | Google Shorts search |
| [**googleGoogleWebSearch**](GoogleApi.md#googleGoogleWebSearch) | **GET** /v1/google/search | Google web search |
| [**googleHotelDetails**](GoogleApi.md#googleHotelDetails) | **GET** /v1/google/hotels/details | Hotel details |
| [**googleImmersiveProductDetail**](GoogleApi.md#googleImmersiveProductDetail) | **GET** /v1/google/products/detail | Immersive product detail |
| [**googleInterestByRegion**](GoogleApi.md#googleInterestByRegion) | **GET** /v1/google/trends/regions | Interest by region |
| [**googleInterestOverTime**](GoogleApi.md#googleInterestOverTime) | **GET** /v1/google/trends/interest | Interest over time |
| [**googleMultiSellerOffersByBarcode**](GoogleApi.md#googleMultiSellerOffersByBarcode) | **GET** /v1/google/shopping/offers | Multi-seller offers by barcode |
| [**googleNewsByTopic**](GoogleApi.md#googleNewsByTopic) | **GET** /v1/google/news/topics | News by topic |
| [**googlePatentDetails**](GoogleApi.md#googlePatentDetails) | **GET** /v1/google/patents/detail | Patent details |
| [**googleRelatedTopicsQueries**](GoogleApi.md#googleRelatedTopicsQueries) | **GET** /v1/google/trends/related | Related topics &amp; queries |
| [**googleResolve**](GoogleApi.md#googleResolve) | **POST** /v1/google/resolve | Resolve |
| [**googleSearchAds**](GoogleApi.md#googleSearchAds) | **GET** /v1/google/ads/search | Search ads |
| [**googleSearchAdvertisers**](GoogleApi.md#googleSearchAdvertisers) | **GET** /v1/google/ads/advertisers | Search advertisers |
| [**googleSearchGoogleImages**](GoogleApi.md#googleSearchGoogleImages) | **GET** /v1/google/images/search | Search Google Images |
| [**googleSearchGoogleJobs**](GoogleApi.md#googleSearchGoogleJobs) | **GET** /v1/google/jobs/search | Search Google Jobs |
| [**googleSearchGoogleMapsPlaces**](GoogleApi.md#googleSearchGoogleMapsPlaces) | **GET** /v1/google/maps/search | Search Google Maps places |
| [**googleSearchGoogleNews**](GoogleApi.md#googleSearchGoogleNews) | **GET** /v1/google/news/search | Search Google News |
| [**googleSearchGoogleScholar**](GoogleApi.md#googleSearchGoogleScholar) | **GET** /v1/google/scholar/search | Search Google Scholar |
| [**googleSearchGoogleTrends**](GoogleApi.md#googleSearchGoogleTrends) | **GET** /v1/google/trends/search | Search Google Trends |
| [**googleSearchGoogleVideos**](GoogleApi.md#googleSearchGoogleVideos) | **GET** /v1/google/videos/search | Search Google Videos |
| [**googleSearchHotels**](GoogleApi.md#googleSearchHotels) | **GET** /v1/google/hotels/search | Search hotels |
| [**googleSearchPatents**](GoogleApi.md#googleSearchPatents) | **GET** /v1/google/patents/search | Search patents |
| [**googleSearchProducts**](GoogleApi.md#googleSearchProducts) | **GET** /v1/google/shopping/search | Search products |
| [**googleSearchScholarAuthorProfiles**](GoogleApi.md#googleSearchScholarAuthorProfiles) | **GET** /v1/google/scholar/profiles | Search Scholar author profiles |
| [**googleTrendingNews**](GoogleApi.md#googleTrendingNews) | **GET** /v1/google/news/trending | Trending news |
| [**googleTrendingNow**](GoogleApi.md#googleTrendingNow) | **GET** /v1/google/trends/trending-now | Trending now |
| [**googleTrendingSearches**](GoogleApi.md#googleTrendingSearches) | **GET** /v1/google/trends/trending | Trending searches |
| [**googleTrendsTopicAutocomplete**](GoogleApi.md#googleTrendsTopicAutocomplete) | **GET** /v1/google/trends/autocomplete | Trends topic autocomplete |


<a id="googleFlightBookingOptions"></a>
# **googleFlightBookingOptions**
> kotlin.Any googleFlightBookingOptions(selectionToken, currency, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Flight booking options

Where a selected flight can be booked (the airline and travel agencies) and at what price. Slower than a flight search.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val selectionToken : kotlin.String = selectionToken_example // kotlin.String | `selection_token` from a `/flights/search` offer (one-way or fully-selected itinerary).
val currency : kotlin.String = currency_example // kotlin.String | ISO-4217 currency code.
val gl : kotlin.String = gl_example // kotlin.String | Country code.
val hl : kotlin.String = hl_example // kotlin.String | Language for the returned `booking_url`.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleFlightBookingOptions(selectionToken, currency, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleFlightBookingOptions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleFlightBookingOptions")
    e.printStackTrace()
}
```

### Parameters
| **selectionToken** | **kotlin.String**| &#x60;selection_token&#x60; from a &#x60;/flights/search&#x60; offer (one-way or fully-selected itinerary). | |
| **currency** | **kotlin.String**| ISO-4217 currency code. | [optional] [default to &quot;USD&quot;] |
| **gl** | **kotlin.String**| Country code. | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language for the returned &#x60;booking_url&#x60;. | [optional] [default to &quot;en&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetAnAd"></a>
# **googleGetAnAd**
> kotlin.Any googleGetAnAd(advertiserId, creativeId, region, political, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get an ad

One ad of the Google Ads Transparency Center with its variants, dates and regions.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val advertiserId : kotlin.String = advertiserId_example // kotlin.String | Advertiser id, e.g. `AR01614014350098432001`.
val creativeId : kotlin.String = creativeId_example // kotlin.String | Creative id, e.g. `CR01234567890123456789`.
val region : kotlin.String = region_example // kotlin.String | Country the ads were shown in, e.g. `US`; `anywhere` for all.
val political : kotlin.Boolean = true // kotlin.Boolean | Only political ads. Accepted but not applied yet.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetAnAd(advertiserId, creativeId, region, political, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetAnAd")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetAnAd")
    e.printStackTrace()
}
```

### Parameters
| **advertiserId** | **kotlin.String**| Advertiser id, e.g. &#x60;AR01614014350098432001&#x60;. | |
| **creativeId** | **kotlin.String**| Creative id, e.g. &#x60;CR01234567890123456789&#x60;. | |
| **region** | **kotlin.String**| Country the ads were shown in, e.g. &#x60;US&#x60;; &#x60;anywhere&#x60; for all. | [optional] [default to &quot;US&quot;] |
| **political** | **kotlin.Boolean**| Only political ads. Accepted but not applied yet. | [optional] [default to false] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetAnAdvertiser"></a>
# **googleGetAnAdvertiser**
> kotlin.Any googleGetAnAdvertiser(advertiserId, region, startDate, endDate, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get an advertiser

An advertiser of the Google Ads Transparency Center: name, country, verification and number of ads.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val advertiserId : kotlin.String = advertiserId_example // kotlin.String | Advertiser id, e.g. `AR01614014350098432001`.
val region : kotlin.String = region_example // kotlin.String | Country the ads were shown in, e.g. `US`; `anywhere` for all.
val startDate : kotlin.String = startDate_example // kotlin.String | Only ads still running on or after this day (YYYY-MM-DD).
val endDate : kotlin.String = endDate_example // kotlin.String | Only ads first shown on or before this day (YYYY-MM-DD).
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetAnAdvertiser(advertiserId, region, startDate, endDate, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetAnAdvertiser")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetAnAdvertiser")
    e.printStackTrace()
}
```

### Parameters
| **advertiserId** | **kotlin.String**| Advertiser id, e.g. &#x60;AR01614014350098432001&#x60;. | |
| **region** | **kotlin.String**| Country the ads were shown in, e.g. &#x60;US&#x60;; &#x60;anywhere&#x60; for all. | [optional] [default to &quot;US&quot;] |
| **startDate** | **kotlin.String**| Only ads still running on or after this day (YYYY-MM-DD). | [optional] |
| **endDate** | **kotlin.String**| Only ads first shown on or before this day (YYYY-MM-DD). | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetAuthorCitationsPerYearChart"></a>
# **googleGetAuthorCitationsPerYearChart**
> kotlin.Any googleGetAuthorCitationsPerYearChart(authorId, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get author citations-per-year chart

Return the citations-per-year chart for a Google Scholar author.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val authorId : kotlin.String = authorId_example // kotlin.String | Scholar user ID
val hl : kotlin.String = hl_example // kotlin.String | Language code
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetAuthorCitationsPerYearChart(authorId, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetAuthorCitationsPerYearChart")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetAuthorCitationsPerYearChart")
    e.printStackTrace()
}
```

### Parameters
| **authorId** | **kotlin.String**| Scholar user ID | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetBusinessPosts"></a>
# **googleGetBusinessPosts**
> kotlin.Any googleGetBusinessPosts(dataId, nextPageToken, gl, hl, placeId, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get business posts

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val dataId : kotlin.String = dataId_example // kotlin.String | Maps data ID
val nextPageToken : kotlin.String = nextPageToken_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val placeId : kotlin.String = placeId_example // kotlin.String | Google place ID (ChIJ...)
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetBusinessPosts(dataId, nextPageToken, gl, hl, placeId, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetBusinessPosts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetBusinessPosts")
    e.printStackTrace()
}
```

### Parameters
| **dataId** | **kotlin.String**| Maps data ID | |
| **nextPageToken** | **kotlin.String**|  | [optional] |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **placeId** | **kotlin.String**| Google place ID (ChIJ...) | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetCitationFormatsForAScholarPaper"></a>
# **googleGetCitationFormatsForAScholarPaper**
> kotlin.Any googleGetCitationFormatsForAScholarPaper(q, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get citation formats for a Scholar paper

Return MLA, APA, Chicago, Harvard, and Vancouver citation formats for a paper.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | The `id` of a `/scholar/search` result, e.g. 'QEhbjTxy5DIJ' (not `inline_links.versions.cluster_id`)
val hl : kotlin.String = hl_example // kotlin.String | Language code
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetCitationFormatsForAScholarPaper(q, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetCitationFormatsForAScholarPaper")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetCitationFormatsForAScholarPaper")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| The &#x60;id&#x60; of a &#x60;/scholar/search&#x60; result, e.g. &#39;QEhbjTxy5DIJ&#39; (not &#x60;inline_links.versions.cluster_id&#x60;) | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetPlaceDetails"></a>
# **googleGetPlaceDetails**
> kotlin.Any googleGetPlaceDetails(placeId, dataId, hl, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get place details

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val placeId : kotlin.String = placeId_example // kotlin.String | 
val dataId : kotlin.String = dataId_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | 
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetPlaceDetails(placeId, dataId, hl, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetPlaceDetails")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetPlaceDetails")
    e.printStackTrace()
}
```

### Parameters
| **placeId** | **kotlin.String**|  | [optional] |
| **dataId** | **kotlin.String**|  | [optional] |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetPlacePhotos"></a>
# **googleGetPlacePhotos**
> kotlin.Any googleGetPlacePhotos(dataId, hl, nextPageToken, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get place photos

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val dataId : kotlin.String = dataId_example // kotlin.String | Maps data ID
val hl : kotlin.String = hl_example // kotlin.String | 
val nextPageToken : kotlin.String = nextPageToken_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | Country code
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetPlacePhotos(dataId, hl, nextPageToken, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetPlacePhotos")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetPlacePhotos")
    e.printStackTrace()
}
```

### Parameters
| **dataId** | **kotlin.String**| Maps data ID | |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **nextPageToken** | **kotlin.String**|  | [optional] |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetPlaceReviews"></a>
# **googleGetPlaceReviews**
> kotlin.Any googleGetPlaceReviews(dataId, sortBy, hl, nextPageToken, results, gl, offset, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get place reviews

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val dataId : kotlin.String = dataId_example // kotlin.String | Maps data ID
val sortBy : kotlin.String = sortBy_example // kotlin.String | qualityScore | newestFirst | ratingHigh | ratingLow
val hl : kotlin.String = hl_example // kotlin.String | 
val nextPageToken : kotlin.String = nextPageToken_example // kotlin.String | Cursor from the previous response's pagination.next; omit for page 1.
val results : kotlin.Long = 789 // kotlin.Long | 
val gl : kotlin.String = gl_example // kotlin.String | Country code
val offset : kotlin.Long = 789 // kotlin.Long | Review offset (0-based)
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetPlaceReviews(dataId, sortBy, hl, nextPageToken, results, gl, offset, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetPlaceReviews")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetPlaceReviews")
    e.printStackTrace()
}
```

### Parameters
| **dataId** | **kotlin.String**| Maps data ID | |
| **sortBy** | **kotlin.String**| qualityScore | newestFirst | ratingHigh | ratingLow | [optional] [default to &quot;qualityScore&quot;] |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **nextPageToken** | **kotlin.String**| Cursor from the previous response&#39;s pagination.next; omit for page 1. | [optional] |
| **results** | **kotlin.Long**|  | [optional] [default to 10L] |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **offset** | **kotlin.Long**| Review offset (0-based) | [optional] [default to 0L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetScholarAuthorProfile"></a>
# **googleGetScholarAuthorProfile**
> kotlin.Any googleGetScholarAuthorProfile(authorId, hl, cstart, pagesize, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get Scholar author profile

Get detailed Google Scholar author profile including articles, stats, co-authors.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val authorId : kotlin.String = authorId_example // kotlin.String | Scholar user ID (the `user` query parameter)
val hl : kotlin.String = hl_example // kotlin.String | Language code
val cstart : kotlin.Long = 789 // kotlin.Long | Articles pagination offset
val pagesize : kotlin.Long = 789 // kotlin.Long | Articles per page
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetScholarAuthorProfile(authorId, hl, cstart, pagesize, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetScholarAuthorProfile")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetScholarAuthorProfile")
    e.printStackTrace()
}
```

### Parameters
| **authorId** | **kotlin.String**| Scholar user ID (the &#x60;user&#x60; query parameter) | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **cstart** | **kotlin.Long**| Articles pagination offset | [optional] [default to 0L] |
| **pagesize** | **kotlin.Long**| Articles per page | [optional] [default to 20L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGetStockIndexQuote"></a>
# **googleGetStockIndexQuote**
> kotlin.Any googleGetStockIndexQuote(q, hl, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get stock/index quote

Get a stock or index quote from Google Finance.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Ticker and exchange (e.g. \"AAPL:NASDAQ\", \"BTC-USD\")
val hl : kotlin.String = hl_example // kotlin.String | Language code
val gl : kotlin.String = gl_example // kotlin.String | Country of the answer, a two-letter code.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGetStockIndexQuote(q, hl, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGetStockIndexQuote")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGetStockIndexQuote")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Ticker and exchange (e.g. \&quot;AAPL:NASDAQ\&quot;, \&quot;BTC-USD\&quot;) | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **gl** | **kotlin.String**| Country of the answer, a two-letter code. | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleAiModeSearch"></a>
# **googleGoogleAiModeSearch**
> kotlin.Any googleGoogleAiModeSearch(q, gl, hl, includeHtml, location, uule, lat, lon, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google AI Mode search

Get AI-generated search results from Google AI Mode.  Returns the structured &#x60;text_blocks&#x60; (paragraphs, headings, comparison &#x60;table&#x60; blocks and lists), a flat &#x60;references&#x60; source list, a compact &#x60;markdown&#x60; rendering of the whole answer and — unless &#x60;include_html&#x60; is false — the raw &#x60;answer_html&#x60; body.  &#x60;location&#x60;, &#x60;uule&#x60; or &#x60;lat&#x60;/&#x60;lon&#x60; localise the answer (\&quot;near me\&quot;, local results) to that place, down to the city or district. Located answers echo a &#x60;location&#x60; object.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query for AI-generated response
val gl : kotlin.String = gl_example // kotlin.String | Google country (market) code. It shapes the answer. Defaults to the `location`'s country when `location` is set.
val hl : kotlin.String = hl_example // kotlin.String | Language code
val includeHtml : kotlin.Boolean = true // kotlin.Boolean | Include the raw `answer_html` (full answer body HTML) in the response. It can be 100s of KB — set false when you only need the structured `text_blocks` + `markdown`.
val location : kotlin.String = location_example // kotlin.String | Answer as if the user were here: a Google canonical location name (e.g. `Wonju-si,Gangwon-do,South Korea`), a Google criteria ID, or an unambiguous short name within `gl`. Use only one of location, uule, or lat/lon.
val uule : kotlin.String = uule_example // kotlin.String | A Google UULE value in its `w+` (canonical name) or `j+` (coordinates) form.
val lat : kotlin.Double = 1.2 // kotlin.Double | Latitude of the user's location (with lon).
val lon : kotlin.Double = 1.2 // kotlin.Double | Longitude of the user's location (with lat).
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleAiModeSearch(q, gl, hl, includeHtml, location, uule, lat, lon, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleAiModeSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleAiModeSearch")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query for AI-generated response | |
| **gl** | **kotlin.String**| Google country (market) code. It shapes the answer. Defaults to the &#x60;location&#x60;&#39;s country when &#x60;location&#x60; is set. | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **includeHtml** | **kotlin.Boolean**| Include the raw &#x60;answer_html&#x60; (full answer body HTML) in the response. It can be 100s of KB — set false when you only need the structured &#x60;text_blocks&#x60; + &#x60;markdown&#x60;. | [optional] [default to true] |
| **location** | **kotlin.String**| Answer as if the user were here: a Google canonical location name (e.g. &#x60;Wonju-si,Gangwon-do,South Korea&#x60;), a Google criteria ID, or an unambiguous short name within &#x60;gl&#x60;. Use only one of location, uule, or lat/lon. | [optional] |
| **uule** | **kotlin.String**| A Google UULE value in its &#x60;w+&#x60; (canonical name) or &#x60;j+&#x60; (coordinates) form. | [optional] |
| **lat** | **kotlin.Double**| Latitude of the user&#39;s location (with lon). | [optional] |
| **lon** | **kotlin.Double**| Longitude of the user&#39;s location (with lat). | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleAiOverviewInlineSerpBlock"></a>
# **googleGoogleAiOverviewInlineSerpBlock**
> kotlin.Any googleGoogleAiOverviewInlineSerpBlock(q, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google AI Overview (inline SERP block)

Get the AI Overview block Google renders inline at the top of a SERP.  Deferred overviews (where Google lazy-loads the block via a follow-up &#x60;&#x60;page_token&#x60;&#x60;) are chased automatically.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query — same shape as a Google Search query
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleAiOverviewInlineSerpBlock(q, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleAiOverviewInlineSerpBlock")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleAiOverviewInlineSerpBlock")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query — same shape as a Google Search query | |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleFlightsCalendarCheapestFarePerDate"></a>
# **googleGoogleFlightsCalendarCheapestFarePerDate**
> kotlin.Any googleGoogleFlightsCalendarCheapestFarePerDate(departureId, arrivalId, outboundDateFrom, outboundDateTo, tripType, tripLengthDays, returnDateFrom, returnDateTo, adults, children, infantsInSeat, infantsOnLap, travelClass, currency, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google Flights calendar — cheapest fare per date

Price a whole range of dates in one call — up to 200 dates per request.  Google Flights&#39; own price graph / date grid: the cheapest fare per departure date instead of one search per date. Prices match &#x60;/flights/search&#x60; exactly.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val departureId : kotlin.String = departureId_example // kotlin.String | Departure airport IATA code or location ID
val arrivalId : kotlin.String = arrivalId_example // kotlin.String | Arrival airport IATA code or location ID
val outboundDateFrom : kotlin.String = outboundDateFrom_example // kotlin.String | First outbound date to price (YYYY-MM-DD)
val outboundDateTo : kotlin.String = outboundDateTo_example // kotlin.String | Last outbound date to price (YYYY-MM-DD). At most 200 days from outbound_date_from, or 14 in date-grid mode.
val tripType : kotlin.String = tripType_example // kotlin.String | one_way | round_trip
val tripLengthDays : kotlin.Long = 789 // kotlin.Long | Round-trip stay length in nights (price-graph mode). Defaults to 7.
val returnDateFrom : kotlin.String = returnDateFrom_example // kotlin.String | Date-grid mode: first return date. With return_date_to, returns the full outbound x return matrix (each range at most 14 days). Round-trip only.
val returnDateTo : kotlin.String = returnDateTo_example // kotlin.String | Date-grid mode: last return date
val adults : kotlin.Long = 789 // kotlin.Long | 
val children : kotlin.Long = 789 // kotlin.Long | 
val infantsInSeat : kotlin.Long = 789 // kotlin.Long | 
val infantsOnLap : kotlin.Long = 789 // kotlin.Long | 
val travelClass : kotlin.String = travelClass_example // kotlin.String | 
val currency : kotlin.String = currency_example // kotlin.String | ISO-4217 currency
val gl : kotlin.String = gl_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | 
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleFlightsCalendarCheapestFarePerDate(departureId, arrivalId, outboundDateFrom, outboundDateTo, tripType, tripLengthDays, returnDateFrom, returnDateTo, adults, children, infantsInSeat, infantsOnLap, travelClass, currency, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleFlightsCalendarCheapestFarePerDate")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleFlightsCalendarCheapestFarePerDate")
    e.printStackTrace()
}
```

### Parameters
| **departureId** | **kotlin.String**| Departure airport IATA code or location ID | |
| **arrivalId** | **kotlin.String**| Arrival airport IATA code or location ID | |
| **outboundDateFrom** | **kotlin.String**| First outbound date to price (YYYY-MM-DD) | |
| **outboundDateTo** | **kotlin.String**| Last outbound date to price (YYYY-MM-DD). At most 200 days from outbound_date_from, or 14 in date-grid mode. | |
| **tripType** | **kotlin.String**| one_way | round_trip | [optional] [default to &quot;one_way&quot;] |
| **tripLengthDays** | **kotlin.Long**| Round-trip stay length in nights (price-graph mode). Defaults to 7. | [optional] |
| **returnDateFrom** | **kotlin.String**| Date-grid mode: first return date. With return_date_to, returns the full outbound x return matrix (each range at most 14 days). Round-trip only. | [optional] |
| **returnDateTo** | **kotlin.String**| Date-grid mode: last return date | [optional] |
| **adults** | **kotlin.Long**|  | [optional] [default to 1L] |
| **children** | **kotlin.Long**|  | [optional] [default to 0L] |
| **infantsInSeat** | **kotlin.Long**|  | [optional] [default to 0L] |
| **infantsOnLap** | **kotlin.Long**|  | [optional] [default to 0L] |
| **travelClass** | **kotlin.String**|  | [optional] [default to &quot;economy&quot;] |
| **currency** | **kotlin.String**| ISO-4217 currency | [optional] [default to &quot;USD&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleFlightsSearch"></a>
# **googleGoogleFlightsSearch**
> kotlin.Any googleGoogleFlightsSearch(departureId, arrivalId, outboundDate, returnDate, tripType, adults, children, infantsInSeat, infantsOnLap, travelClass, currency, gl, hl, stops, maxPrice, sortBy, departureToken, legs, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google Flights search

Search Google Flights for available itineraries.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val departureId : kotlin.String = departureId_example // kotlin.String | Departure airport IATA code or location ID
val arrivalId : kotlin.String = arrivalId_example // kotlin.String | Arrival airport IATA code or location ID
val outboundDate : kotlin.String = outboundDate_example // kotlin.String | Outbound date (YYYY-MM-DD)
val returnDate : kotlin.String = returnDate_example // kotlin.String | Return date (round-trip only)
val tripType : kotlin.String = tripType_example // kotlin.String | round_trip | one_way | multi_city
val adults : kotlin.Long = 789 // kotlin.Long | 
val children : kotlin.Long = 789 // kotlin.Long | 
val infantsInSeat : kotlin.Long = 789 // kotlin.Long | 
val infantsOnLap : kotlin.Long = 789 // kotlin.Long | 
val travelClass : kotlin.String = travelClass_example // kotlin.String | 
val currency : kotlin.String = currency_example // kotlin.String | ISO-4217 currency
val gl : kotlin.String = gl_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | 
val stops : kotlin.String = stops_example // kotlin.String | 
val maxPrice : kotlin.Long = 789 // kotlin.Long | 
val sortBy : kotlin.String = sortBy_example // kotlin.String | top (Google's order) | price (cheapest first)
val departureToken : kotlin.String = departureToken_example // kotlin.String | A round-trip offer's departure_token; returns the return-leg flights for that selected outbound (round-trip only).
val legs : kotlin.String = legs_example // kotlin.String | Multi-city trips only (`trip_type=multi_city`): a JSON array of 2-5 flights, each `{\"departure_id\",\"arrival_id\",\"date\"}`. `departure_id`, `arrival_id` and `outbound_date` are then ignored. Each offer is one of the last flight's options, together with the first option (the cheapest with `sort_by=price`) for every flight before it, and `price` is for the whole trip.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleFlightsSearch(departureId, arrivalId, outboundDate, returnDate, tripType, adults, children, infantsInSeat, infantsOnLap, travelClass, currency, gl, hl, stops, maxPrice, sortBy, departureToken, legs, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleFlightsSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleFlightsSearch")
    e.printStackTrace()
}
```

### Parameters
| **departureId** | **kotlin.String**| Departure airport IATA code or location ID | |
| **arrivalId** | **kotlin.String**| Arrival airport IATA code or location ID | |
| **outboundDate** | **kotlin.String**| Outbound date (YYYY-MM-DD) | |
| **returnDate** | **kotlin.String**| Return date (round-trip only) | [optional] |
| **tripType** | **kotlin.String**| round_trip | one_way | multi_city | [optional] [default to &quot;round_trip&quot;] |
| **adults** | **kotlin.Long**|  | [optional] [default to 1L] |
| **children** | **kotlin.Long**|  | [optional] [default to 0L] |
| **infantsInSeat** | **kotlin.Long**|  | [optional] [default to 0L] |
| **infantsOnLap** | **kotlin.Long**|  | [optional] [default to 0L] |
| **travelClass** | **kotlin.String**|  | [optional] [default to &quot;economy&quot;] |
| **currency** | **kotlin.String**| ISO-4217 currency | [optional] [default to &quot;USD&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **stops** | **kotlin.String**|  | [optional] [default to &quot;any&quot;] |
| **maxPrice** | **kotlin.Long**|  | [optional] |
| **sortBy** | **kotlin.String**| top (Google&#39;s order) | price (cheapest first) | [optional] [default to top] [enum: top, price] |
| **departureToken** | **kotlin.String**| A round-trip offer&#39;s departure_token; returns the return-leg flights for that selected outbound (round-trip only). | [optional] |
| **legs** | **kotlin.String**| Multi-city trips only (&#x60;trip_type&#x3D;multi_city&#x60;): a JSON array of 2-5 flights, each &#x60;{\&quot;departure_id\&quot;,\&quot;arrival_id\&quot;,\&quot;date\&quot;}&#x60;. &#x60;departure_id&#x60;, &#x60;arrival_id&#x60; and &#x60;outbound_date&#x60; are then ignored. Each offer is one of the last flight&#39;s options, together with the first option (the cheapest with &#x60;sort_by&#x3D;price&#x60;) for every flight before it, and &#x60;price&#x60; is for the whole trip. | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleLensVisualSearch"></a>
# **googleGoogleLensVisualSearch**
> kotlin.Any googleGoogleLensVisualSearch(url, query, country, language, gl, hl, product, visualMatches, exactMatches, imageOnlyFallback, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google Lens visual search

Google Lens visual search.  Response carries &#x60;&#x60;lens_results&#x60;&#x60; with &#x60;&#x60;title&#x60;&#x60; / &#x60;&#x60;source&#x60;&#x60; / &#x60;&#x60;source_favicon&#x60;&#x60; / &#x60;&#x60;thumbnail&#x60;&#x60; / &#x60;&#x60;original_thumbnail&#x60;&#x60; / &#x60;&#x60;rating&#x60;&#x60; / &#x60;&#x60;reviews&#x60;&#x60; / &#x60;&#x60;in_stock&#x60;&#x60;, plus &#x60;&#x60;price&#x60;&#x60; (&#x60;&#x60;{value, currency, extracted}&#x60;&#x60;) and the raw &#x60;&#x60;tag&#x60;&#x60; chip it is parsed from, on shoppable matches. &#x60;&#x60;related_searches&#x60;&#x60; chips come alongside. Legacy &#x60;&#x60;results&#x60;&#x60; alias kept for backwards compat.  &#x60;&#x60;query&#x60;&#x60; refines the grid with text. &#x60;&#x60;exact_matches&#x3D;true&#x60;&#x60; returns just the pages hosting the image, each flagged &#x60;&#x60;exact_match: true&#x60;&#x60;, instead of the broad grid — available for most images (8 of 10 in sampling) and falling back to the grid otherwise. &#x60;&#x60;product&#x3D;true&#x60;&#x60; narrows the grid to the tiles Google marked buyable. &#x60;&#x60;visual_matches&#x3D;false&#x60;&#x60; cannot be honoured: visual matches are the only grid served. Anything that could not be applied — including an exact-match lookup that came back empty — is named in the &#x60;&#x60;warnings&#x60;&#x60; array rather than silently dropped.  &#x60;&#x60;image_only_fallback&#x3D;true&#x60;&#x60; is for texts Google does not answer, whatever the image: the matches for the image alone come back instead of an error, with &#x60;&#x60;query_applied: false&#x60;&#x60; and a warning.  When Google has no matches for an image — it filters explicit images and matches removed under DMCA — the response is &#x60;&#x60;404&#x60;&#x60; with &#x60;&#x60;error: lens_no_visual_matches&#x60;&#x60;. That is Google&#39;s final answer for the image: it is not charged, and retrying will not change it.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val url : kotlin.String = url_example // kotlin.String | Public URL of the image to search visually
val query : kotlin.String = query_example // kotlin.String | Optional text refinement (e.g. 'pizza')
val country : kotlin.String = country_example // kotlin.String | ISO country code (alias for gl)
val language : kotlin.String = language_example // kotlin.String | Language code (alias for hl)
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val product : kotlin.Boolean = true // kotlin.Boolean | Only the tiles Google marked buyable (price + stock), drawn from the same grid
val visualMatches : kotlin.Boolean = true // kotlin.Boolean | Always true in practice — `false` is reported back in `warnings`
val exactMatches : kotlin.Boolean = true // kotlin.Boolean | Return only the pages hosting this image, flagged exact_match. Available for most images (8/10 in sampling); falls back to the full grid otherwise, saying so in warnings
val imageOnlyFallback : kotlin.Boolean = true // kotlin.Boolean | When Google does not answer the image together with `query`, return the matches for the image alone instead of an error, after about 15 seconds. `query_applied` in the response says whether the text was used, and `warnings` says when it was not. No effect without `query`.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleLensVisualSearch(url, query, country, language, gl, hl, product, visualMatches, exactMatches, imageOnlyFallback, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleLensVisualSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleLensVisualSearch")
    e.printStackTrace()
}
```

### Parameters
| **url** | **kotlin.String**| Public URL of the image to search visually | |
| **query** | **kotlin.String**| Optional text refinement (e.g. &#39;pizza&#39;) | [optional] |
| **country** | **kotlin.String**| ISO country code (alias for gl) | [optional] |
| **language** | **kotlin.String**| Language code (alias for hl) | [optional] |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **product** | **kotlin.Boolean**| Only the tiles Google marked buyable (price + stock), drawn from the same grid | [optional] [default to false] |
| **visualMatches** | **kotlin.Boolean**| Always true in practice — &#x60;false&#x60; is reported back in &#x60;warnings&#x60; | [optional] [default to true] |
| **exactMatches** | **kotlin.Boolean**| Return only the pages hosting this image, flagged exact_match. Available for most images (8/10 in sampling); falls back to the full grid otherwise, saying so in warnings | [optional] [default to false] |
| **imageOnlyFallback** | **kotlin.Boolean**| When Google does not answer the image together with &#x60;query&#x60;, return the matches for the image alone instead of an error, after about 15 seconds. &#x60;query_applied&#x60; in the response says whether the text was used, and &#x60;warnings&#x60; says when it was not. No effect without &#x60;query&#x60;. | [optional] [default to false] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleLightWebSearch"></a>
# **googleGoogleLightWebSearch**
> kotlin.Any googleGoogleLightWebSearch(q, gl, hl, num, start, domain, location, uule, lr, tbs, safe, filter, nfpr, requireResolvedLinks, output, oq, sourceid, ie, googleDomain, lat, lon, radius, colorScheme, tbm, udm, noCache, asDt, asEpq, asEq, asLq, asNlo, asNhi, asOq, asQ, asQdr, asRq, asSitesearch, device, userAgent, cr, ludocid, lsig, kgmid, si, ibp, uds, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google Light web search

Google web results only: organic results, most with the result&#39;s own URL.  Costs 10 credits per successful request, compared with 20 credits for Google Search. Failed requests are not billed. A typical response takes about 1 second.  The JSON has &#x60;search_parameters&#x60;, &#x60;search_metadata&#x60;, &#x60;search_information&#x60; (&#x60;query_displayed&#x60;, &#x60;url&#x60;), &#x60;organic_results&#x60; and &#x60;pagination&#x60; (&#x60;current&#x60;). Each organic result has &#x60;position&#x60;, &#x60;title&#x60;, &#x60;link&#x60;, &#x60;displayed_link&#x60;, &#x60;snippet&#x60;, &#x60;rank&#x60; and &#x60;page_rank&#x60;. Fields without a value are left out, never null, so a result can lack &#x60;displayed_link&#x60; or &#x60;snippet&#x60;. &#x60;organic_results&#x60; is &#x60;[]&#x60; when Google has no results for the query.  Most results come with &#x60;link&#x60; set to the result&#39;s own URL. A result whose URL Google still hides behind a redirect (&#x60;https://www.google.com/goto?url&#x3D;...&#x60;) keeps that redirect in &#x60;link&#x60; and also carries &#x60;link_token&#x60; and &#x60;retry_after_seconds&#x60; (0 means it can be resolved right away). Send those results to &#x60;POST /v1/google/resolve&#x60; (0 credits) to get their URLs. A result whose &#x60;link&#x60; is already the real URL has neither field.  &#x60;num&#x60; (1-100), &#x60;start&#x60;, &#x60;site:&#x60; and &#x60;inurl:&#x60;, location (&#x60;location&#x60;, &#x60;uule&#x60;, or &#x60;lat&#x60;/&#x60;lon&#x60;/&#x60;radius&#x60;), &#x60;gl&#x60;, &#x60;hl&#x60;, &#x60;safe&#x60;, &#x60;tbs&#x60;, &#x60;lr&#x60;, &#x60;cr&#x60;, &#x60;nfpr&#x60;, &#x60;filter&#x60; and the &#x60;as_*&#x60; parameters all apply. &#x60;device&#x60; and &#x60;user_agent&#x60; are echoed in &#x60;search_metadata&#x60; but do not change the results. &#x60;output&#x3D;html&#x60; returns Google&#39;s results page HTML instead of JSON.  Light has no ads, Knowledge Graph, AI Overview, People Also Ask, local results, news, videos or related searches: use &#x60;GET /v1/google/search&#x60; for those. &#x60;tbm&#x60;, &#x60;udm&#x60; other than &#x60;14&#x60; or &#x60;web&#x60;, &#x60;ludocid&#x60;, &#x60;lsig&#x60;, &#x60;kgmid&#x60;, &#x60;ibp&#x60; and &#x60;uds&#x60; answer 422. A 503 with &#x60;Retry-After: 1&#x60; means the results could not be fetched this time. It is not billed, so retry.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query (supports Google operators)
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val num : kotlin.Long = 789 // kotlin.Long | 
val start : kotlin.Long = 789 // kotlin.Long | Page offset (0, 10, 20...)
val domain : kotlin.String = domain_example // kotlin.String | Google domain
val location : kotlin.String = location_example // kotlin.String | City-level geo-targeting
val uule : kotlin.String = uule_example // kotlin.String | Encoded location
val lr : kotlin.String = lr_example // kotlin.String | Language restrict (e.g. lang_en)
val tbs : kotlin.String = tbs_example // kotlin.String | Time filter (e.g. qdr:d)
val safe : kotlin.String = safe_example // kotlin.String | Safe search: off or active
val filter : kotlin.Long = 789 // kotlin.Long | 
val nfpr : kotlin.Long = 789 // kotlin.Long | Disable auto-correction
val requireResolvedLinks : kotlin.Boolean = true // kotlin.Boolean | Accepted for compatibility with `GET /v1/google/search`. It does not apply to Light: a Light result whose link is still a Google redirect carries a `link_token` for `POST /v1/google/resolve`.
val output : kotlin.String = output_example // kotlin.String | 
val oq : kotlin.String = oq_example // kotlin.String | Original query sent to Google. Defaults to q; an empty string omits it.
val sourceid : kotlin.String = sourceid_example // kotlin.String | Google source identifier. Defaults to chrome; an empty string omits it.
val ie : kotlin.String = ie_example // kotlin.String | Google input encoding hint. Defaults to UTF-8; an empty string omits it.
val googleDomain : kotlin.String = googleDomain_example // kotlin.String | Alias for domain; Google requests use google.com with country targeting.
val lat : kotlin.Double = 1.2 // kotlin.Double | Latitude; supply together with lon instead of location or uule.
val lon : kotlin.Double = 1.2 // kotlin.Double | Longitude; supply together with lat.
val radius : kotlin.Double = 1.2 // kotlin.Double | Location accuracy in meters; requires lat/lon or a named city with a known center.
val colorScheme : kotlin.String = colorScheme_example // kotlin.String | Google color scheme.
val tbm : kotlin.String = tbm_example // kotlin.String | Not supported on Light: any value answers 422. Light returns web results only; use `GET /v1/google/search` or a dedicated API for other search types.
val udm : kotlin.String = udm_example // kotlin.String | Only 14 or web (web results) is accepted; any other value answers 422.
val noCache : kotlin.Boolean = true // kotlin.Boolean | Ignored: responses are never cached.
val asDt : kotlin.String = asDt_example // kotlin.String | Site restriction mode: i includes, e excludes as_sitesearch.
val asEpq : kotlin.String = asEpq_example // kotlin.String | Exact phrase.
val asEq : kotlin.String = asEq_example // kotlin.String | Words to exclude.
val asLq : kotlin.String = asLq_example // kotlin.String | Find pages linking to this URL; availability depends on Google.
val asNlo : kotlin.String = asNlo_example // kotlin.String | Numeric range minimum.
val asNhi : kotlin.String = asNhi_example // kotlin.String | Numeric range maximum.
val asOq : kotlin.String = asOq_example // kotlin.String | Match any of these words.
val asQ : kotlin.String = asQ_example // kotlin.String | Additional query words.
val asQdr : kotlin.String = asQdr_example // kotlin.String | Time range, such as d, w, m or y1.
val asRq : kotlin.String = asRq_example // kotlin.String | Related URL; availability depends on Google.
val asSitesearch : kotlin.String = asSitesearch_example // kotlin.String | Restrict results to a site.
val device : kotlin.String = device_example // kotlin.String | Accepted and echoed in `search_metadata.requested_device`. Does not change Light results.
val userAgent : kotlin.String = userAgent_example // kotlin.String | Accepted; `search_metadata.custom_user_agent` says whether it was sent. Does not change Light results.
val cr : kotlin.String = cr_example // kotlin.String | Country restrict.
val ludocid : kotlin.String = ludocid_example // kotlin.String | Place CID. Not supported on Light: answers 422.
val lsig : kotlin.String = lsig_example // kotlin.String | Map view ID. Not supported on Light: answers 422.
val kgmid : kotlin.String = kgmid_example // kotlin.String | Knowledge Graph entity ID. Not supported on Light: answers 422.
val si : kotlin.String = si_example // kotlin.String | Cached Google parameters.
val ibp : kotlin.String = ibp_example // kotlin.String | Layout control. Not supported on Light: answers 422.
val uds : kotlin.String = uds_example // kotlin.String | Google filter string. Not supported on Light: answers 422.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleLightWebSearch(q, gl, hl, num, start, domain, location, uule, lr, tbs, safe, filter, nfpr, requireResolvedLinks, output, oq, sourceid, ie, googleDomain, lat, lon, radius, colorScheme, tbm, udm, noCache, asDt, asEpq, asEq, asLq, asNlo, asNhi, asOq, asQ, asQdr, asRq, asSitesearch, device, userAgent, cr, ludocid, lsig, kgmid, si, ibp, uds, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleLightWebSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleLightWebSearch")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query (supports Google operators) | |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **num** | **kotlin.Long**|  | [optional] [default to 10L] |
| **start** | **kotlin.Long**| Page offset (0, 10, 20...) | [optional] [default to 0L] |
| **domain** | **kotlin.String**| Google domain | [optional] [default to &quot;google.com&quot;] |
| **location** | **kotlin.String**| City-level geo-targeting | [optional] |
| **uule** | **kotlin.String**| Encoded location | [optional] |
| **lr** | **kotlin.String**| Language restrict (e.g. lang_en) | [optional] |
| **tbs** | **kotlin.String**| Time filter (e.g. qdr:d) | [optional] |
| **safe** | **kotlin.String**| Safe search: off or active | [optional] [default to &quot;off&quot;] |
| **filter** | **kotlin.Long**|  | [optional] |
| **nfpr** | **kotlin.Long**| Disable auto-correction | [optional] [default to 0L] |
| **requireResolvedLinks** | **kotlin.Boolean**| Accepted for compatibility with &#x60;GET /v1/google/search&#x60;. It does not apply to Light: a Light result whose link is still a Google redirect carries a &#x60;link_token&#x60; for &#x60;POST /v1/google/resolve&#x60;. | [optional] [default to false] |
| **output** | **kotlin.String**|  | [optional] [default to json] [enum: json, html] |
| **oq** | **kotlin.String**| Original query sent to Google. Defaults to q; an empty string omits it. | [optional] |
| **sourceid** | **kotlin.String**| Google source identifier. Defaults to chrome; an empty string omits it. | [optional] [default to &quot;chrome&quot;] |
| **ie** | **kotlin.String**| Google input encoding hint. Defaults to UTF-8; an empty string omits it. | [optional] [default to &quot;UTF-8&quot;] |
| **googleDomain** | **kotlin.String**| Alias for domain; Google requests use google.com with country targeting. | [optional] |
| **lat** | **kotlin.Double**| Latitude; supply together with lon instead of location or uule. | [optional] |
| **lon** | **kotlin.Double**| Longitude; supply together with lat. | [optional] |
| **radius** | **kotlin.Double**| Location accuracy in meters; requires lat/lon or a named city with a known center. | [optional] |
| **colorScheme** | **kotlin.String**| Google color scheme. | [optional] [enum: light, dark] |
| **tbm** | **kotlin.String**| Not supported on Light: any value answers 422. Light returns web results only; use &#x60;GET /v1/google/search&#x60; or a dedicated API for other search types. | [optional] [enum: isch, lcl, vid, nws, shop, pts, bks] |
| **udm** | **kotlin.String**| Only 14 or web (web results) is accepted; any other value answers 422. | [optional] |
| **noCache** | **kotlin.Boolean**| Ignored: responses are never cached. | [optional] [default to false] |
| **asDt** | **kotlin.String**| Site restriction mode: i includes, e excludes as_sitesearch. | [optional] |
| **asEpq** | **kotlin.String**| Exact phrase. | [optional] |
| **asEq** | **kotlin.String**| Words to exclude. | [optional] |
| **asLq** | **kotlin.String**| Find pages linking to this URL; availability depends on Google. | [optional] |
| **asNlo** | **kotlin.String**| Numeric range minimum. | [optional] |
| **asNhi** | **kotlin.String**| Numeric range maximum. | [optional] |
| **asOq** | **kotlin.String**| Match any of these words. | [optional] |
| **asQ** | **kotlin.String**| Additional query words. | [optional] |
| **asQdr** | **kotlin.String**| Time range, such as d, w, m or y1. | [optional] |
| **asRq** | **kotlin.String**| Related URL; availability depends on Google. | [optional] |
| **asSitesearch** | **kotlin.String**| Restrict results to a site. | [optional] |
| **device** | **kotlin.String**| Accepted and echoed in &#x60;search_metadata.requested_device&#x60;. Does not change Light results. | [optional] |
| **userAgent** | **kotlin.String**| Accepted; &#x60;search_metadata.custom_user_agent&#x60; says whether it was sent. Does not change Light results. | [optional] |
| **cr** | **kotlin.String**| Country restrict. | [optional] |
| **ludocid** | **kotlin.String**| Place CID. Not supported on Light: answers 422. | [optional] |
| **lsig** | **kotlin.String**| Map view ID. Not supported on Light: answers 422. | [optional] |
| **kgmid** | **kotlin.String**| Knowledge Graph entity ID. Not supported on Light: answers 422. | [optional] |
| **si** | **kotlin.String**| Cached Google parameters. | [optional] |
| **ibp** | **kotlin.String**| Layout control. Not supported on Light: answers 422. | [optional] |
| **uds** | **kotlin.String**| Google filter string. Not supported on Light: answers 422. | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleScraperHealthCheck"></a>
# **googleGoogleScraperHealthCheck**
> kotlin.Any googleGoogleScraperHealthCheck()

Google scraper health check

Check health of the Google scraper service.  Accepts &#x60;&#x60;HEAD&#x60;&#x60; so external uptime checkers (UptimeRobot uses HEAD by default for HTTP monitors) don&#39;t get a 405 Method Not Allowed.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
try {
    val result : kotlin.Any = apiInstance.googleGoogleScraperHealthCheck()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleScraperHealthCheck")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleScraperHealthCheck")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleScraperHealthCheckHead"></a>
# **googleGoogleScraperHealthCheckHead**
> kotlin.Any googleGoogleScraperHealthCheckHead()

Google scraper health check

Check health of the Google scraper service.  Accepts &#x60;&#x60;HEAD&#x60;&#x60; so external uptime checkers (UptimeRobot uses HEAD by default for HTTP monitors) don&#39;t get a 405 Method Not Allowed.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
try {
    val result : kotlin.Any = apiInstance.googleGoogleScraperHealthCheckHead()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleScraperHealthCheckHead")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleScraperHealthCheckHead")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleSearchSuggestions"></a>
# **googleGoogleSearchSuggestions**
> kotlin.Any googleGoogleSearchSuggestions(q, hl, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google search suggestions

Get Google search autocomplete suggestions.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query to get suggestions for
val hl : kotlin.String = hl_example // kotlin.String | Language code
val gl : kotlin.String = gl_example // kotlin.String | Country code
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleSearchSuggestions(q, hl, gl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleSearchSuggestions")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleSearchSuggestions")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query to get suggestions for | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleShortsSearch"></a>
# **googleGoogleShortsSearch**
> kotlin.Any googleGoogleShortsSearch(q, gl, hl, domain, num, start, safe, nfpr, tbs, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google Shorts search

Return short-form video results (YouTube Shorts, TikToks) from Google Shorts mode.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val domain : kotlin.String = domain_example // kotlin.String | Google domain
val num : kotlin.Long = 789 // kotlin.Long | Results per page
val start : kotlin.Long = 789 // kotlin.Long | Pagination offset
val safe : kotlin.String = safe_example // kotlin.String | SafeSearch: `active` or `off`.
val nfpr : kotlin.Long = 789 // kotlin.Long | `1` turns off results for a corrected spelling.
val tbs : kotlin.String = tbs_example // kotlin.String | Google's own advanced filter string.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleShortsSearch(q, gl, hl, domain, num, start, safe, nfpr, tbs, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleShortsSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleShortsSearch")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query | |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **domain** | **kotlin.String**| Google domain | [optional] [default to &quot;google.com&quot;] |
| **num** | **kotlin.Long**| Results per page | [optional] [default to 20L] |
| **start** | **kotlin.Long**| Pagination offset | [optional] [default to 0L] |
| **safe** | **kotlin.String**| SafeSearch: &#x60;active&#x60; or &#x60;off&#x60;. | [optional] [default to &quot;off&quot;] |
| **nfpr** | **kotlin.Long**| &#x60;1&#x60; turns off results for a corrected spelling. | [optional] [default to 0L] |
| **tbs** | **kotlin.String**| Google&#39;s own advanced filter string. | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleGoogleWebSearch"></a>
# **googleGoogleWebSearch**
> kotlin.Any googleGoogleWebSearch(q, gl, hl, num, start, domain, device, userAgent, requireResolvedLinks, output, location, lr, tbs, safe, uule, filter, nfpr, cr, ludocid, lsig, kgmid, si, ibp, uds, aiOverview, includeAds, mode, expandRelatedQuestions, oq, sourceid, ie, googleDomain, lat, lon, radius, colorScheme, tbm, udm, noCache, asDt, asEpq, asEq, asLq, asNlo, asNhi, asOq, asQ, asQdr, asRq, asSitesearch, pages, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Google web search

Search Google and get structured results (organic, ads, KG, AI overview, PAA).

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query (supports Google operators)
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val num : kotlin.Long = 789 // kotlin.Long | 
val start : kotlin.Long = 789 // kotlin.Long | Page offset (0, 10, 20...)
val domain : kotlin.String = domain_example // kotlin.String | Google domain
val device : kotlin.String = device_example // kotlin.String | Device target: desktop, mobile, iphone, android, tablet
val userAgent : kotlin.String = userAgent_example // kotlin.String | Custom User-Agent (overrides device)
val requireResolvedLinks : kotlin.Boolean = true // kotlin.Boolean | Require direct organic result URLs: Google redirect links are resolved before the response is sent. JSON only. Returns HTTP 503 (not billed) when the links cannot all be resolved in time; retry, or leave it off and resolve them later with `POST /v1/google/resolve`.
val output : kotlin.String = output_example // kotlin.String | Response format: json (parsed) or html (raw SERP)
val location : kotlin.String = location_example // kotlin.String | City-level geo-targeting
val lr : kotlin.String = lr_example // kotlin.String | Language restrict (e.g. lang_en)
val tbs : kotlin.String = tbs_example // kotlin.String | Time filter (e.g. qdr:d)
val safe : kotlin.String = safe_example // kotlin.String | 
val uule : kotlin.String = uule_example // kotlin.String | UULE encoded location
val filter : kotlin.Long = 789 // kotlin.Long | Show omitted results
val nfpr : kotlin.Long = 789 // kotlin.Long | Disable auto-correction
val cr : kotlin.String = cr_example // kotlin.String | Country restrict
val ludocid : kotlin.String = ludocid_example // kotlin.String | Google Place CID
val lsig : kotlin.String = lsig_example // kotlin.String | Knowledge Graph map ID
val kgmid : kotlin.String = kgmid_example // kotlin.String | Knowledge Graph entity ID
val si : kotlin.String = si_example // kotlin.String | Cached search params
val ibp : kotlin.String = ibp_example // kotlin.String | Layout control
val uds : kotlin.String = uds_example // kotlin.String | Google filter string
val aiOverview : kotlin.Boolean = true // kotlin.Boolean | Chase deferred AI Overview page_token with a follow-up fetch and merge the result. Adds ~1s when the SERP defers the overview; the request price is unchanged.
val includeAds : kotlin.Boolean = true // kotlin.Boolean | When the results page has no text ads, read them from Google's ad preview for the same search, country and location. search_metadata.ads_status says present, absent (Google sent the preview and it had no ads) or unavailable (a retry may return them). Adds a few seconds when the preview is needed. First page of JSON results only.
val mode : kotlin.String = mode_example // kotlin.String | 
val expandRelatedQuestions : kotlin.String = expandRelatedQuestions_example // kotlin.String | Open all People Also Ask answers (true) or the first N (0-99).
val oq : kotlin.String = oq_example // kotlin.String | Original query sent to Google. Defaults to q; an empty string omits it.
val sourceid : kotlin.String = sourceid_example // kotlin.String | Google source identifier. Defaults to chrome; an empty string omits it.
val ie : kotlin.String = ie_example // kotlin.String | Google input encoding hint. Defaults to UTF-8; an empty string omits it.
val googleDomain : kotlin.String = googleDomain_example // kotlin.String | Alias for domain; Google requests use google.com with country targeting.
val lat : kotlin.Double = 1.2 // kotlin.Double | Latitude; supply together with lon instead of location or uule.
val lon : kotlin.Double = 1.2 // kotlin.Double | Longitude; supply together with lat.
val radius : kotlin.Double = 1.2 // kotlin.Double | Location accuracy in meters; requires lat/lon or a named city with a known center.
val colorScheme : kotlin.String = colorScheme_example // kotlin.String | Google color scheme.
val tbm : kotlin.String = tbm_example // kotlin.String | Google search type. Use output=html for verticals; dedicated APIs provide parsed vertical results.
val udm : kotlin.String = udm_example // kotlin.String | Google result filter: web or 14 for web, 18 for forums. Other verticals require output=html.
val noCache : kotlin.Boolean = true // kotlin.Boolean | Ignored: responses are never cached.
val asDt : kotlin.String = asDt_example // kotlin.String | Site restriction mode: i includes, e excludes as_sitesearch.
val asEpq : kotlin.String = asEpq_example // kotlin.String | Exact phrase.
val asEq : kotlin.String = asEq_example // kotlin.String | Words to exclude.
val asLq : kotlin.String = asLq_example // kotlin.String | Find pages linking to this URL; availability depends on Google.
val asNlo : kotlin.String = asNlo_example // kotlin.String | Numeric range minimum.
val asNhi : kotlin.String = asNhi_example // kotlin.String | Numeric range maximum.
val asOq : kotlin.String = asOq_example // kotlin.String | Match any of these words.
val asQ : kotlin.String = asQ_example // kotlin.String | Additional query words.
val asQdr : kotlin.String = asQdr_example // kotlin.String | Time range, such as d, w, m or y1.
val asRq : kotlin.String = asRq_example // kotlin.String | Related URL; availability depends on Google.
val asSitesearch : kotlin.String = asSitesearch_example // kotlin.String | Restrict results to a site.
val pages : kotlin.Long = 789 // kotlin.Long | Consecutive result pages to fetch together as one consistent set of pages, starting at start. Requires output=html. With pages above 1 the response is JSON: pages[] with each page's html. Each page is billed as one Search request; a request that cannot deliver every page fails with 503 (X-Upstream-Status: 502) and is not billed.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleGoogleWebSearch(q, gl, hl, num, start, domain, device, userAgent, requireResolvedLinks, output, location, lr, tbs, safe, uule, filter, nfpr, cr, ludocid, lsig, kgmid, si, ibp, uds, aiOverview, includeAds, mode, expandRelatedQuestions, oq, sourceid, ie, googleDomain, lat, lon, radius, colorScheme, tbm, udm, noCache, asDt, asEpq, asEq, asLq, asNlo, asNhi, asOq, asQ, asQdr, asRq, asSitesearch, pages, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleGoogleWebSearch")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleGoogleWebSearch")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query (supports Google operators) | |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **num** | **kotlin.Long**|  | [optional] [default to 10L] |
| **start** | **kotlin.Long**| Page offset (0, 10, 20...) | [optional] [default to 0L] |
| **domain** | **kotlin.String**| Google domain | [optional] [default to &quot;google.com&quot;] |
| **device** | **kotlin.String**| Device target: desktop, mobile, iphone, android, tablet | [optional] [default to desktop] [enum: desktop, mobile, iphone, android, tablet] |
| **userAgent** | **kotlin.String**| Custom User-Agent (overrides device) | [optional] |
| **requireResolvedLinks** | **kotlin.Boolean**| Require direct organic result URLs: Google redirect links are resolved before the response is sent. JSON only. Returns HTTP 503 (not billed) when the links cannot all be resolved in time; retry, or leave it off and resolve them later with &#x60;POST /v1/google/resolve&#x60;. | [optional] [default to false] |
| **output** | **kotlin.String**| Response format: json (parsed) or html (raw SERP) | [optional] [default to json] [enum: json, html] |
| **location** | **kotlin.String**| City-level geo-targeting | [optional] |
| **lr** | **kotlin.String**| Language restrict (e.g. lang_en) | [optional] |
| **tbs** | **kotlin.String**| Time filter (e.g. qdr:d) | [optional] |
| **safe** | **kotlin.String**|  | [optional] [default to &quot;off&quot;] |
| **uule** | **kotlin.String**| UULE encoded location | [optional] |
| **filter** | **kotlin.Long**| Show omitted results | [optional] |
| **nfpr** | **kotlin.Long**| Disable auto-correction | [optional] [default to 0L] |
| **cr** | **kotlin.String**| Country restrict | [optional] |
| **ludocid** | **kotlin.String**| Google Place CID | [optional] |
| **lsig** | **kotlin.String**| Knowledge Graph map ID | [optional] |
| **kgmid** | **kotlin.String**| Knowledge Graph entity ID | [optional] |
| **si** | **kotlin.String**| Cached search params | [optional] |
| **ibp** | **kotlin.String**| Layout control | [optional] |
| **uds** | **kotlin.String**| Google filter string | [optional] |
| **aiOverview** | **kotlin.Boolean**| Chase deferred AI Overview page_token with a follow-up fetch and merge the result. Adds ~1s when the SERP defers the overview; the request price is unchanged. | [optional] [default to false] |
| **includeAds** | **kotlin.Boolean**| When the results page has no text ads, read them from Google&#39;s ad preview for the same search, country and location. search_metadata.ads_status says present, absent (Google sent the preview and it had no ads) or unavailable (a retry may return them). Adds a few seconds when the preview is needed. First page of JSON results only. | [optional] [default to false] |
| **mode** | **kotlin.String**|  | [optional] [default to full] [enum: full, fast] |
| **expandRelatedQuestions** | **kotlin.String**| Open all People Also Ask answers (true) or the first N (0-99). | [optional] |
| **oq** | **kotlin.String**| Original query sent to Google. Defaults to q; an empty string omits it. | [optional] |
| **sourceid** | **kotlin.String**| Google source identifier. Defaults to chrome; an empty string omits it. | [optional] [default to &quot;chrome&quot;] |
| **ie** | **kotlin.String**| Google input encoding hint. Defaults to UTF-8; an empty string omits it. | [optional] [default to &quot;UTF-8&quot;] |
| **googleDomain** | **kotlin.String**| Alias for domain; Google requests use google.com with country targeting. | [optional] |
| **lat** | **kotlin.Double**| Latitude; supply together with lon instead of location or uule. | [optional] |
| **lon** | **kotlin.Double**| Longitude; supply together with lat. | [optional] |
| **radius** | **kotlin.Double**| Location accuracy in meters; requires lat/lon or a named city with a known center. | [optional] |
| **colorScheme** | **kotlin.String**| Google color scheme. | [optional] [enum: light, dark] |
| **tbm** | **kotlin.String**| Google search type. Use output&#x3D;html for verticals; dedicated APIs provide parsed vertical results. | [optional] [enum: isch, lcl, vid, nws, shop, pts, bks] |
| **udm** | **kotlin.String**| Google result filter: web or 14 for web, 18 for forums. Other verticals require output&#x3D;html. | [optional] |
| **noCache** | **kotlin.Boolean**| Ignored: responses are never cached. | [optional] [default to false] |
| **asDt** | **kotlin.String**| Site restriction mode: i includes, e excludes as_sitesearch. | [optional] |
| **asEpq** | **kotlin.String**| Exact phrase. | [optional] |
| **asEq** | **kotlin.String**| Words to exclude. | [optional] |
| **asLq** | **kotlin.String**| Find pages linking to this URL; availability depends on Google. | [optional] |
| **asNlo** | **kotlin.String**| Numeric range minimum. | [optional] |
| **asNhi** | **kotlin.String**| Numeric range maximum. | [optional] |
| **asOq** | **kotlin.String**| Match any of these words. | [optional] |
| **asQ** | **kotlin.String**| Additional query words. | [optional] |
| **asQdr** | **kotlin.String**| Time range, such as d, w, m or y1. | [optional] |
| **asRq** | **kotlin.String**| Related URL; availability depends on Google. | [optional] |
| **asSitesearch** | **kotlin.String**| Restrict results to a site. | [optional] |
| **pages** | **kotlin.Long**| Consecutive result pages to fetch together as one consistent set of pages, starting at start. Requires output&#x3D;html. With pages above 1 the response is JSON: pages[] with each page&#39;s html. Each page is billed as one Search request; a request that cannot deliver every page fails with 503 (X-Upstream-Status: 502) and is not billed. | [optional] [default to 1L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleHotelDetails"></a>
# **googleHotelDetails**
> kotlin.Any googleHotelDetails(propertyToken, checkIn, checkOut, adults, currency, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Hotel details

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val propertyToken : kotlin.String = propertyToken_example // kotlin.String | Property token
val checkIn : kotlin.String = checkIn_example // kotlin.String | YYYY-MM-DD
val checkOut : kotlin.String = checkOut_example // kotlin.String | YYYY-MM-DD
val adults : kotlin.Long = 789 // kotlin.Long | 
val currency : kotlin.String = currency_example // kotlin.String | ISO 4217 code the rates are given in, any currency Google Hotels offers (USD, EUR, GBP, JPY, ...); another code is a 422
val gl : kotlin.String = gl_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | Language code
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleHotelDetails(propertyToken, checkIn, checkOut, adults, currency, gl, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleHotelDetails")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleHotelDetails")
    e.printStackTrace()
}
```

### Parameters
| **propertyToken** | **kotlin.String**| Property token | |
| **checkIn** | **kotlin.String**| YYYY-MM-DD | |
| **checkOut** | **kotlin.String**| YYYY-MM-DD | |
| **adults** | **kotlin.Long**|  | [optional] [default to 2L] |
| **currency** | **kotlin.String**| ISO 4217 code the rates are given in, any currency Google Hotels offers (USD, EUR, GBP, JPY, ...); another code is a 422 | [optional] [default to &quot;USD&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleImmersiveProductDetail"></a>
# **googleImmersiveProductDetail**
> kotlin.Any googleImmersiveProductDetail(pageToken, productId, q, gl, hl, catalogId, imageDocid, headlineOfferDocid, mid, includeOffers, includeVariants, domain, resolveDeepUrls, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Immersive product detail

Get deep product details from Google&#39;s immersive product page.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val pageToken : kotlin.String = pageToken_example // kotlin.String | The ``page_token`` of a ``/shopping/search`` result (also in its ``scrapebadger_product_detail_link``). Carries the product, query and market, so ``product_id`` and ``q`` are not needed with it.
val productId : kotlin.String = productId_example // kotlin.String | Google Shopping ``gpcid`` — the product_id returned on ``/shopping/search`` tiles. Required unless ``page_token`` is given.
val q : kotlin.String = q_example // kotlin.String | Original search query that surfaced the product. Required with ``product_id``.
val gl : kotlin.String = gl_example // kotlin.String | Country code (ISO 3166 alpha-2)
val hl : kotlin.String = hl_example // kotlin.String | Language code
val catalogId : kotlin.String = catalogId_example // kotlin.String | Optional ``catalogid`` from the Shopping tile (more complete results).
val imageDocid : kotlin.String = imageDocid_example // kotlin.String | Optional ``imageDocid`` for higher-fidelity images.
val headlineOfferDocid : kotlin.String = headlineOfferDocid_example // kotlin.String | Optional ``headlineOfferDocid`` to pin the featured seller.
val mid : kotlin.String = mid_example // kotlin.String | Optional Google Knowledge-Graph ``mid``.
val includeOffers : kotlin.Boolean = true // kotlin.Boolean | When true, also return the full merchant-offer list. Adds ~1 s.
val includeVariants : kotlin.Boolean = true // kotlin.Boolean | When true, also return size/colour variants. Adds ~1 s.
val domain : kotlin.String = domain_example // kotlin.String | Google domain (\"google.com\" / \"google.co.uk\" / …) to look the product up on.
val resolveDeepUrls : kotlin.Boolean = true // kotlin.Boolean | When true (only meaningful with `include_offers=true`), every offer whose `link` is still Google's redirect (`https://www.google.com/goto?url=...`) gets the merchant's own product URL, read from the product's seller pages. Usually adds 10–30 s. An offer whose merchant is not on those pages keeps the redirect, which still opens the store in a browser.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleImmersiveProductDetail(pageToken, productId, q, gl, hl, catalogId, imageDocid, headlineOfferDocid, mid, includeOffers, includeVariants, domain, resolveDeepUrls, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleImmersiveProductDetail")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleImmersiveProductDetail")
    e.printStackTrace()
}
```

### Parameters
| **pageToken** | **kotlin.String**| The &#x60;&#x60;page_token&#x60;&#x60; of a &#x60;&#x60;/shopping/search&#x60;&#x60; result (also in its &#x60;&#x60;scrapebadger_product_detail_link&#x60;&#x60;). Carries the product, query and market, so &#x60;&#x60;product_id&#x60;&#x60; and &#x60;&#x60;q&#x60;&#x60; are not needed with it. | [optional] |
| **productId** | **kotlin.String**| Google Shopping &#x60;&#x60;gpcid&#x60;&#x60; — the product_id returned on &#x60;&#x60;/shopping/search&#x60;&#x60; tiles. Required unless &#x60;&#x60;page_token&#x60;&#x60; is given. | [optional] |
| **q** | **kotlin.String**| Original search query that surfaced the product. Required with &#x60;&#x60;product_id&#x60;&#x60;. | [optional] |
| **gl** | **kotlin.String**| Country code (ISO 3166 alpha-2) | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **catalogId** | **kotlin.String**| Optional &#x60;&#x60;catalogid&#x60;&#x60; from the Shopping tile (more complete results). | [optional] |
| **imageDocid** | **kotlin.String**| Optional &#x60;&#x60;imageDocid&#x60;&#x60; for higher-fidelity images. | [optional] |
| **headlineOfferDocid** | **kotlin.String**| Optional &#x60;&#x60;headlineOfferDocid&#x60;&#x60; to pin the featured seller. | [optional] |
| **mid** | **kotlin.String**| Optional Google Knowledge-Graph &#x60;&#x60;mid&#x60;&#x60;. | [optional] |
| **includeOffers** | **kotlin.Boolean**| When true, also return the full merchant-offer list. Adds ~1 s. | [optional] [default to false] |
| **includeVariants** | **kotlin.Boolean**| When true, also return size/colour variants. Adds ~1 s. | [optional] [default to false] |
| **domain** | **kotlin.String**| Google domain (\&quot;google.com\&quot; / \&quot;google.co.uk\&quot; / …) to look the product up on. | [optional] [default to &quot;google.com&quot;] |
| **resolveDeepUrls** | **kotlin.Boolean**| When true (only meaningful with &#x60;include_offers&#x3D;true&#x60;), every offer whose &#x60;link&#x60; is still Google&#39;s redirect (&#x60;https://www.google.com/goto?url&#x3D;...&#x60;) gets the merchant&#39;s own product URL, read from the product&#39;s seller pages. Usually adds 10–30 s. An offer whose merchant is not on those pages keeps the redirect, which still opens the store in a browser. | [optional] [default to false] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleInterestByRegion"></a>
# **googleInterestByRegion**
> kotlin.Any googleInterestByRegion(q, geo, date, resolution, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Interest by region

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search term
val geo : kotlin.String = geo_example // kotlin.String | 
val date : kotlin.String = date_example // kotlin.String | 
val resolution : kotlin.String = resolution_example // kotlin.String | Region granularity. `auto` (default) uses Google's widget default, which is `COUNTRY` for worldwide queries and `REGION` (state/province) for single-country queries. Overriding to `COUNTRY` when `geo` is set returns HTTP 400 from Google — use `REGION`, `DMA`, or `CITY` in that case.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleInterestByRegion(q, geo, date, resolution, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleInterestByRegion")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleInterestByRegion")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search term | |
| **geo** | **kotlin.String**|  | [optional] [default to &quot;&quot;] |
| **date** | **kotlin.String**|  | [optional] [default to &quot;today 12-m&quot;] |
| **resolution** | **kotlin.String**| Region granularity. &#x60;auto&#x60; (default) uses Google&#39;s widget default, which is &#x60;COUNTRY&#x60; for worldwide queries and &#x60;REGION&#x60; (state/province) for single-country queries. Overriding to &#x60;COUNTRY&#x60; when &#x60;geo&#x60; is set returns HTTP 400 from Google — use &#x60;REGION&#x60;, &#x60;DMA&#x60;, or &#x60;CITY&#x60; in that case. | [optional] [default to auto] [enum: COUNTRY, REGION, DMA, CITY, auto] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleInterestOverTime"></a>
# **googleInterestOverTime**
> kotlin.Any googleInterestOverTime(q, geo, date, category, gprop, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Interest over time

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search terms
val geo : kotlin.String = geo_example // kotlin.String | 
val date : kotlin.String = date_example // kotlin.String | 
val category : kotlin.Long = 789 // kotlin.Long | Category filter (0 = all)
val gprop : kotlin.String = gprop_example // kotlin.String | Property: web, images, news, froogle, youtube
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleInterestOverTime(q, geo, date, category, gprop, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleInterestOverTime")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleInterestOverTime")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search terms | |
| **geo** | **kotlin.String**|  | [optional] [default to &quot;&quot;] |
| **date** | **kotlin.String**|  | [optional] [default to &quot;today 12-m&quot;] |
| **category** | **kotlin.Long**| Category filter (0 &#x3D; all) | [optional] [default to 0L] |
| **gprop** | **kotlin.String**| Property: web, images, news, froogle, youtube | [optional] [default to &quot;&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleMultiSellerOffersByBarcode"></a>
# **googleMultiSellerOffersByBarcode**
> kotlin.Any googleMultiSellerOffersByBarcode(barcode, catalogId, gl, hl, domain, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Multi-seller offers by barcode

Google Shopping seller offers (source + price + link per merchant) for a product identified either by &#x60;&#x60;barcode&#x60;&#x60; or by its Google Shopping &#x60;&#x60;catalog_id&#x60;&#x60;. A &#x60;&#x60;barcode&#x60;&#x60; that matches no product is a 404.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val barcode : kotlin.String = barcode_example // kotlin.String | Product barcode — GTIN-8 / UPC-A / EAN-13 / GTIN-14
val catalogId : kotlin.String = catalogId_example // kotlin.String | Google Shopping catalogid (the `catalog_id` on /shopping/search tiles, or `prds=catalogid:<id>` in a Google Shopping URL). Alternative to `barcode`; exactly one of the two is required
val gl : kotlin.String = gl_example // kotlin.String | Country code (ISO 3166 alpha-2)
val hl : kotlin.String = hl_example // kotlin.String | Language code
val domain : kotlin.String = domain_example // kotlin.String | Google domain
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleMultiSellerOffersByBarcode(barcode, catalogId, gl, hl, domain, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleMultiSellerOffersByBarcode")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleMultiSellerOffersByBarcode")
    e.printStackTrace()
}
```

### Parameters
| **barcode** | **kotlin.String**| Product barcode — GTIN-8 / UPC-A / EAN-13 / GTIN-14 | [optional] |
| **catalogId** | **kotlin.String**| Google Shopping catalogid (the &#x60;catalog_id&#x60; on /shopping/search tiles, or &#x60;prds&#x3D;catalogid:&lt;id&gt;&#x60; in a Google Shopping URL). Alternative to &#x60;barcode&#x60;; exactly one of the two is required | [optional] |
| **gl** | **kotlin.String**| Country code (ISO 3166 alpha-2) | [optional] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **domain** | **kotlin.String**| Google domain | [optional] [default to &quot;google.com&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleNewsByTopic"></a>
# **googleNewsByTopic**
> kotlin.Any googleNewsByTopic(topic, hl, gl, maxResults, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

News by topic

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val topic : kotlin.String = topic_example // kotlin.String | Topic name
val hl : kotlin.String = hl_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | 
val maxResults : kotlin.Long = 789 // kotlin.Long | 
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleNewsByTopic(topic, hl, gl, maxResults, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleNewsByTopic")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleNewsByTopic")
    e.printStackTrace()
}
```

### Parameters
| **topic** | **kotlin.String**| Topic name | |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;US&quot;] |
| **maxResults** | **kotlin.Long**|  | [optional] [default to 10L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googlePatentDetails"></a>
# **googlePatentDetails**
> kotlin.Any googlePatentDetails(patentId, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Patent details

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val patentId : kotlin.String = patentId_example // kotlin.String | Patent number
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googlePatentDetails(patentId, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googlePatentDetails")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googlePatentDetails")
    e.printStackTrace()
}
```

### Parameters
| **patentId** | **kotlin.String**| Patent number | |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleRelatedTopicsQueries"></a>
# **googleRelatedTopicsQueries**
> kotlin.Any googleRelatedTopicsQueries(q, geo, date, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Related topics &amp; queries

Related queries for a search term. Related topics are not available.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search term
val geo : kotlin.String = geo_example // kotlin.String | 
val date : kotlin.String = date_example // kotlin.String | 
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleRelatedTopicsQueries(q, geo, date, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleRelatedTopicsQueries")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleRelatedTopicsQueries")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search term | |
| **geo** | **kotlin.String**|  | [optional] [default to &quot;&quot;] |
| **date** | **kotlin.String**|  | [optional] [default to &quot;today 12-m&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleResolve"></a>
# **googleResolve**
> GoogleResolveResponse googleResolve(googleResolveRequest)

Resolve

Get the URLs of search results whose &#x60;link&#x60; is still a Google redirect. Costs 0 credits.  Google hides a result&#39;s URL behind a redirect (&#x60;https://www.google.com/goto?url&#x3D;...&#x60;) and paces how fast a result page&#39;s links can be followed. &#x60;GET /v1/google/search&#x60; and &#x60;GET /v1/google/light/search&#x60; give every organic result whose &#x60;link&#x60; is still such a redirect a &#x60;link_token&#x60; and &#x60;retry_after_seconds&#x60; (0 means it can be resolved right away). Search gives the sources of an AI Overview (&#x60;ai_overview.references&#x60;) and of an opened People Also Ask question the same two fields. A result whose &#x60;link&#x60; is already the real URL has no token. Send the results that have a &#x60;link_token&#x60; here, 1 to 25 per call.  Each row comes back in the order sent, in one of three states:  - Resolved: &#x60;link&#x60; is the result&#39;s own URL and there is no &#x60;link_token&#x60;. - Not ready: &#x60;link_token&#x60; is the token to send next time (it can differ from the one   sent) and &#x60;retry_after_seconds&#x60; is how long to wait, at least 1. - Failed: &#x60;link_token&#x60; and &#x60;error&#x60;. Do not send this token again.  The top-level &#x60;retry_after_seconds&#x60; is the smallest wait among the rows that are not ready, or null. Wait that long, then send the rows that are not ready again. A token sent early is not an error: its row comes back not ready with the wait that is left.  Typical timing: calling again after each &#x60;retry_after_seconds&#x60;, all ten links of a result page are known 45 to 70 seconds after the search. Once the result page is about 160 seconds old, one call returns every remaining link.  An invalid body answers 422. The async request forms do not apply to this endpoint.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val googleResolveRequest : GoogleResolveRequest =  // GoogleResolveRequest | 
try {
    val result : GoogleResolveResponse = apiInstance.googleResolve(googleResolveRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleResolve")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleResolve")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **googleResolveRequest** | [**GoogleResolveRequest**](GoogleResolveRequest.md)|  | |

### Return type

[**GoogleResolveResponse**](GoogleResolveResponse.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="googleSearchAds"></a>
# **googleSearchAds**
> kotlin.Any googleSearchAds(advertiserId, query, region, platform, format, startDate, endDate, political, num, cursor, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search ads

Ads in the Google Ads Transparency Center, by advertiser id or by domain or name.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val advertiserId : kotlin.String = advertiserId_example // kotlin.String | Advertiser id. Give this or `query`.
val query : kotlin.String = query_example // kotlin.String | Domain or advertiser name. Give this or `advertiser_id`.
val region : kotlin.String = region_example // kotlin.String | Country the ads were shown in, e.g. `US`; `anywhere` for all.
val platform : kotlin.String = platform_example // kotlin.String | Google product the ads ran on: `SEARCH`, `MAPS`, `PLAY`, `SHOPPING` or `YOUTUBE`. Checked but not applied yet: see `filters_applied`.
val format : kotlin.String = format_example // kotlin.String | Ad format: `TEXT`, `IMAGE` or `VIDEO`. Applied to the returned page.
val startDate : kotlin.String = startDate_example // kotlin.String | Only ads still running on or after this day (YYYY-MM-DD).
val endDate : kotlin.String = endDate_example // kotlin.String | Only ads first shown on or before this day (YYYY-MM-DD).
val political : kotlin.Boolean = true // kotlin.Boolean | Only political ads. Accepted but not applied yet.
val num : kotlin.Long = 789 // kotlin.Long | Most ads to return, 1-100.
val cursor : kotlin.String = cursor_example // kotlin.String | `next_page_token` of the previous page.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchAds(advertiserId, query, region, platform, format, startDate, endDate, political, num, cursor, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchAds")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchAds")
    e.printStackTrace()
}
```

### Parameters
| **advertiserId** | **kotlin.String**| Advertiser id. Give this or &#x60;query&#x60;. | [optional] |
| **query** | **kotlin.String**| Domain or advertiser name. Give this or &#x60;advertiser_id&#x60;. | [optional] |
| **region** | **kotlin.String**| Country the ads were shown in, e.g. &#x60;US&#x60;; &#x60;anywhere&#x60; for all. | [optional] [default to &quot;US&quot;] |
| **platform** | **kotlin.String**| Google product the ads ran on: &#x60;SEARCH&#x60;, &#x60;MAPS&#x60;, &#x60;PLAY&#x60;, &#x60;SHOPPING&#x60; or &#x60;YOUTUBE&#x60;. Checked but not applied yet: see &#x60;filters_applied&#x60;. | [optional] |
| **format** | **kotlin.String**| Ad format: &#x60;TEXT&#x60;, &#x60;IMAGE&#x60; or &#x60;VIDEO&#x60;. Applied to the returned page. | [optional] |
| **startDate** | **kotlin.String**| Only ads still running on or after this day (YYYY-MM-DD). | [optional] |
| **endDate** | **kotlin.String**| Only ads first shown on or before this day (YYYY-MM-DD). | [optional] |
| **political** | **kotlin.Boolean**| Only political ads. Accepted but not applied yet. | [optional] [default to false] |
| **num** | **kotlin.Long**| Most ads to return, 1-100. | [optional] [default to 40L] |
| **cursor** | **kotlin.String**| &#x60;next_page_token&#x60; of the previous page. | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchAdvertisers"></a>
# **googleSearchAdvertisers**
> kotlin.Any googleSearchAdvertisers(query, region, num, numDomains, country, cursor, fuzzy, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search advertisers

Find advertisers and domains in the Google Ads Transparency Center by name.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val query : kotlin.String = query_example // kotlin.String | Advertiser name or domain, at least 2 characters.
val region : kotlin.String = region_example // kotlin.String | Country the ads were shown in, e.g. `US`; `anywhere` for all.
val num : kotlin.Long = 789 // kotlin.Long | Most advertisers to return.
val numDomains : kotlin.Long = 789 // kotlin.Long | Most domains to return.
val country : kotlin.String = country_example // kotlin.String | Only advertisers based in this country (two-letter code).
val cursor : kotlin.String = cursor_example // kotlin.String | `next_page_token` of the previous page.
val fuzzy : kotlin.Boolean = true // kotlin.Boolean | Also return misspelled and look-alike names. Costs three lookups.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchAdvertisers(query, region, num, numDomains, country, cursor, fuzzy, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchAdvertisers")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchAdvertisers")
    e.printStackTrace()
}
```

### Parameters
| **query** | **kotlin.String**| Advertiser name or domain, at least 2 characters. | |
| **region** | **kotlin.String**| Country the ads were shown in, e.g. &#x60;US&#x60;; &#x60;anywhere&#x60; for all. | [optional] [default to &quot;US&quot;] |
| **num** | **kotlin.Long**| Most advertisers to return. | [optional] [default to 10L] |
| **numDomains** | **kotlin.Long**| Most domains to return. | [optional] [default to 10L] |
| **country** | **kotlin.String**| Only advertisers based in this country (two-letter code). | [optional] |
| **cursor** | **kotlin.String**| &#x60;next_page_token&#x60; of the previous page. | [optional] |
| **fuzzy** | **kotlin.Boolean**| Also return misspelled and look-alike names. Costs three lookups. | [optional] [default to false] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchGoogleImages"></a>
# **googleSearchGoogleImages**
> kotlin.Any googleSearchGoogleImages(q, gl, hl, tbs, imgsz, imgcolor, imgtype, safe, page, results, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Google Images

Search Google Images for visual content.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Image search query
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val tbs : kotlin.String = tbs_example // kotlin.String | Time/filter string (e.g. qdr:d)
val imgsz : kotlin.String = imgsz_example // kotlin.String | Image size: l, m, i, xXl
val imgcolor : kotlin.String = imgcolor_example // kotlin.String | Image color filter
val imgtype : kotlin.String = imgtype_example // kotlin.String | Image type: face, photo, clipart
val safe : kotlin.String = safe_example // kotlin.String | Safe search
val page : kotlin.Long = 789 // kotlin.Long | Page number
val results : kotlin.Long = 789 // kotlin.Long | Most images to return, 1-500.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchGoogleImages(q, gl, hl, tbs, imgsz, imgcolor, imgtype, safe, page, results, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchGoogleImages")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchGoogleImages")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Image search query | |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **tbs** | **kotlin.String**| Time/filter string (e.g. qdr:d) | [optional] |
| **imgsz** | **kotlin.String**| Image size: l, m, i, xXl | [optional] |
| **imgcolor** | **kotlin.String**| Image color filter | [optional] |
| **imgtype** | **kotlin.String**| Image type: face, photo, clipart | [optional] |
| **safe** | **kotlin.String**| Safe search | [optional] [default to &quot;off&quot;] |
| **page** | **kotlin.Long**| Page number | [optional] [default to 0L] |
| **results** | **kotlin.Long**| Most images to return, 1-500. | [optional] [default to 100L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchGoogleJobs"></a>
# **googleSearchGoogleJobs**
> kotlin.Any googleSearchGoogleJobs(q, location, gl, hl, language, country, domain, jobType, datePosted, ltype, chips, uds, uule, lrad, mode, nextPageToken, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Google Jobs

Search Google Jobs. Page with &#x60;next_page_token&#x60; until &#x60;pagination.next&#x60; is null.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Job title, keywords
val location : kotlin.String = location_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | Language code, e.g. 'de'
val language : kotlin.String = language_example // kotlin.String | Result language; overrides `hl`
val country : kotlin.String = country_example // kotlin.String | Country code; overrides `gl`
val domain : kotlin.String = domain_example // kotlin.String | Google domain, e.g. google.de
val jobType : kotlin.String = jobType_example // kotlin.String | FULLTIME | PARTTIME | CONTRACTOR | INTERN
val datePosted : kotlin.String = datePosted_example // kotlin.String | today | 3days | week | month
val ltype : kotlin.String = ltype_example // kotlin.String | Work location: remote | work_from_home | hybrid | onsite
val chips : kotlin.String = chips_example // kotlin.String | Google Jobs filter chips, comma-separated
val uds : kotlin.String = uds_example // kotlin.String | A filter's `uds` token from the `filters` of a previous response
val uule : kotlin.String = uule_example // kotlin.String | Google UULE location
val lrad : kotlin.String = lrad_example // kotlin.String | Search radius around the location
val mode : kotlin.String = mode_example // kotlin.String | serp (default): Google Jobs, the listings from across the web that Google Search shows for the query and location. rpc: only job openings at Google itself (Google Careers).
val nextPageToken : kotlin.String = nextPageToken_example // kotlin.String | `pagination.next` from the previous page
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchGoogleJobs(q, location, gl, hl, language, country, domain, jobType, datePosted, ltype, chips, uds, uule, lrad, mode, nextPageToken, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchGoogleJobs")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchGoogleJobs")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Job title, keywords | |
| **location** | **kotlin.String**|  | [optional] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code, e.g. &#39;de&#39; | [optional] [default to &quot;en&quot;] |
| **language** | **kotlin.String**| Result language; overrides &#x60;hl&#x60; | [optional] |
| **country** | **kotlin.String**| Country code; overrides &#x60;gl&#x60; | [optional] |
| **domain** | **kotlin.String**| Google domain, e.g. google.de | [optional] [default to &quot;google.com&quot;] |
| **jobType** | **kotlin.String**| FULLTIME | PARTTIME | CONTRACTOR | INTERN | [optional] |
| **datePosted** | **kotlin.String**| today | 3days | week | month | [optional] |
| **ltype** | **kotlin.String**| Work location: remote | work_from_home | hybrid | onsite | [optional] |
| **chips** | **kotlin.String**| Google Jobs filter chips, comma-separated | [optional] |
| **uds** | **kotlin.String**| A filter&#39;s &#x60;uds&#x60; token from the &#x60;filters&#x60; of a previous response | [optional] |
| **uule** | **kotlin.String**| Google UULE location | [optional] |
| **lrad** | **kotlin.String**| Search radius around the location | [optional] |
| **mode** | **kotlin.String**| serp (default): Google Jobs, the listings from across the web that Google Search shows for the query and location. rpc: only job openings at Google itself (Google Careers). | [optional] [default to serp] [enum: serp, rpc] |
| **nextPageToken** | **kotlin.String**| &#x60;pagination.next&#x60; from the previous page | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchGoogleMapsPlaces"></a>
# **googleSearchGoogleMapsPlaces**
> kotlin.Any googleSearchGoogleMapsPlaces(q, ll, gl, hl, start, page, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Google Maps places

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query
val ll : kotlin.String = ll_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | 
val start : kotlin.Long = 789 // kotlin.Long | 
val page : kotlin.Long = 789 // kotlin.Long | 1-based page of 20 places (page 2 is start=20); wins over start. pagination.next is the next page's number, null on the last page.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchGoogleMapsPlaces(q, ll, gl, hl, start, page, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchGoogleMapsPlaces")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchGoogleMapsPlaces")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query | |
| **ll** | **kotlin.String**|  | [optional] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **start** | **kotlin.Long**|  | [optional] [default to 0L] |
| **page** | **kotlin.Long**| 1-based page of 20 places (page 2 is start&#x3D;20); wins over start. pagination.next is the next page&#39;s number, null on the last page. | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchGoogleNews"></a>
# **googleSearchGoogleNews**
> kotlin.Any googleSearchGoogleNews(q, hl, gl, maxResults, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Google News

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query
val hl : kotlin.String = hl_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | 
val maxResults : kotlin.Long = 789 // kotlin.Long | 
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchGoogleNews(q, hl, gl, maxResults, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchGoogleNews")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchGoogleNews")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query | |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;US&quot;] |
| **maxResults** | **kotlin.Long**|  | [optional] [default to 10L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchGoogleScholar"></a>
# **googleSearchGoogleScholar**
> kotlin.Any googleSearchGoogleScholar(q, hl, asYlo, asYhi, asSdt, page, num, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Google Scholar

Search Google Scholar for scholarly articles.  Each result ships with its doc &#x60;&#x60;id&#x60;&#x60;, &#x60;&#x60;type&#x60;&#x60; badge ([BOOK]/[PDF]/...), wrapped &#x60;&#x60;inline_links&#x60;&#x60; (versions + cited_by + related), PDF &#x60;&#x60;resources&#x60;&#x60; list, and structured &#x60;&#x60;authors&#x60;&#x60; (with &#x60;&#x60;author_id&#x60;&#x60; for profiled authors — pipe straight into &#x60;&#x60;/scholar/author&#x60;&#x60;). The envelope also carries the same list as &#x60;&#x60;scholar_results&#x60;&#x60;, plus &#x60;&#x60;related_searches&#x60;&#x60; and matched &#x60;&#x60;profiles&#x60;&#x60; cards.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query for scholarly articles
val hl : kotlin.String = hl_example // kotlin.String | Language code
val asYlo : kotlin.Long = 789 // kotlin.Long | Year from (e.g. 2020)
val asYhi : kotlin.Long = 789 // kotlin.Long | Year to (e.g. 2024)
val asSdt : kotlin.String = asSdt_example // kotlin.String | Search type: 0=exclude patents, 7=include
val page : kotlin.Long = 789 // kotlin.Long | Page number (0-based)
val num : kotlin.Long = 789 // kotlin.Long | Results per page (max 20)
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchGoogleScholar(q, hl, asYlo, asYhi, asSdt, page, num, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchGoogleScholar")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchGoogleScholar")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query for scholarly articles | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **asYlo** | **kotlin.Long**| Year from (e.g. 2020) | [optional] |
| **asYhi** | **kotlin.Long**| Year to (e.g. 2024) | [optional] |
| **asSdt** | **kotlin.String**| Search type: 0&#x3D;exclude patents, 7&#x3D;include | [optional] [default to &quot;0&quot;] |
| **page** | **kotlin.Long**| Page number (0-based) | [optional] [default to 0L] |
| **num** | **kotlin.Long**| Results per page (max 20) | [optional] [default to 10L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchGoogleTrends"></a>
# **googleSearchGoogleTrends**
> kotlin.Any googleSearchGoogleTrends(q, dataType, geo, date, cat, gprop, region, language, tz, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Google Trends

One endpoint for every kind of Google Trends data: pick interest over time, interest by region or related queries with &#x60;data_type&#x60;.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search term(s). Up to 5 comma-separated terms for TIMESERIES / GEO_MAP; single term for GEO_MAP_0 / RELATED_TOPICS / RELATED_QUERIES. Also accepts a topic MID.
val dataType : kotlin.String = dataType_example // kotlin.String | Dispatch on: TIMESERIES (interest over time), GEO_MAP (compared breakdown, multi-query), GEO_MAP_0 (interest by region, single query), RELATED_TOPICS (top + rising topics; currently not available), RELATED_QUERIES (top + rising queries).
val geo : kotlin.String = geo_example // kotlin.String | Country / region code (e.g. US, GB, US-CA).
val date : kotlin.String = date_example // kotlin.String | Time range.
val cat : kotlin.Long = 789 // kotlin.Long | Category filter ID (0 = all).
val gprop : kotlin.String = gprop_example // kotlin.String | Property filter: \"\" (web), \"images\", \"news\", \"froogle\", \"youtube\".
val region : kotlin.String = region_example // kotlin.String | Geo resolution for GEO_MAP / GEO_MAP_0: COUNTRY / REGION / DMA / CITY. Omit to use the widget's own default.
val language : kotlin.String = language_example // kotlin.String | Alias for `hl`. Defaults to en-US.
val tz : kotlin.String = tz_example // kotlin.String | Timezone offset in minutes.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchGoogleTrends(q, dataType, geo, date, cat, gprop, region, language, tz, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchGoogleTrends")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchGoogleTrends")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search term(s). Up to 5 comma-separated terms for TIMESERIES / GEO_MAP; single term for GEO_MAP_0 / RELATED_TOPICS / RELATED_QUERIES. Also accepts a topic MID. | |
| **dataType** | **kotlin.String**| Dispatch on: TIMESERIES (interest over time), GEO_MAP (compared breakdown, multi-query), GEO_MAP_0 (interest by region, single query), RELATED_TOPICS (top + rising topics; currently not available), RELATED_QUERIES (top + rising queries). | [optional] [default to TIMESERIES] [enum: TIMESERIES, GEO_MAP, GEO_MAP_0, RELATED_TOPICS, RELATED_QUERIES] |
| **geo** | **kotlin.String**| Country / region code (e.g. US, GB, US-CA). | [optional] [default to &quot;&quot;] |
| **date** | **kotlin.String**| Time range. | [optional] [default to &quot;today 12-m&quot;] |
| **cat** | **kotlin.Long**| Category filter ID (0 &#x3D; all). | [optional] [default to 0L] |
| **gprop** | **kotlin.String**| Property filter: \&quot;\&quot; (web), \&quot;images\&quot;, \&quot;news\&quot;, \&quot;froogle\&quot;, \&quot;youtube\&quot;. | [optional] [default to &quot;&quot;] |
| **region** | **kotlin.String**| Geo resolution for GEO_MAP / GEO_MAP_0: COUNTRY / REGION / DMA / CITY. Omit to use the widget&#39;s own default. | [optional] |
| **language** | **kotlin.String**| Alias for &#x60;hl&#x60;. Defaults to en-US. | [optional] |
| **tz** | **kotlin.String**| Timezone offset in minutes. | [optional] [default to &quot;0&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchGoogleVideos"></a>
# **googleSearchGoogleVideos**
> kotlin.Any googleSearchGoogleVideos(q, gl, hl, tbs, safe, page, domain, location, uule, lr, nfpr, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Google Videos

Search Google for video results.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Video search query
val gl : kotlin.String = gl_example // kotlin.String | Country code
val hl : kotlin.String = hl_example // kotlin.String | Language code
val tbs : kotlin.String = tbs_example // kotlin.String | Time filter (e.g. qdr:d)
val safe : kotlin.String = safe_example // kotlin.String | Safe search
val page : kotlin.Long = 789 // kotlin.Long | Page number
val domain : kotlin.String = domain_example // kotlin.String | Google domain to search.
val location : kotlin.String = location_example // kotlin.String | Place to search from.
val uule : kotlin.String = uule_example // kotlin.String | Google's own encoded location.
val lr : kotlin.String = lr_example // kotlin.String | Only results in these languages, e.g. `lang_en`.
val nfpr : kotlin.Long = 789 // kotlin.Long | `1` turns off results for a corrected spelling.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchGoogleVideos(q, gl, hl, tbs, safe, page, domain, location, uule, lr, nfpr, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchGoogleVideos")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchGoogleVideos")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Video search query | |
| **gl** | **kotlin.String**| Country code | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **tbs** | **kotlin.String**| Time filter (e.g. qdr:d) | [optional] |
| **safe** | **kotlin.String**| Safe search | [optional] [default to &quot;off&quot;] |
| **page** | **kotlin.Long**| Page number | [optional] [default to 0L] |
| **domain** | **kotlin.String**| Google domain to search. | [optional] [default to &quot;google.com&quot;] |
| **location** | **kotlin.String**| Place to search from. | [optional] |
| **uule** | **kotlin.String**| Google&#39;s own encoded location. | [optional] |
| **lr** | **kotlin.String**| Only results in these languages, e.g. &#x60;lang_en&#x60;. | [optional] |
| **nfpr** | **kotlin.Long**| &#x60;1&#x60; turns off results for a corrected spelling. | [optional] [default to 0L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchHotels"></a>
# **googleSearchHotels**
> kotlin.Any googleSearchHotels(q, checkIn, checkOut, adults, children, currency, gl, hl, sortBy, minPrice, maxPrice, hotelClass, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search hotels

Hotels for a place or hotel name and dates, with &#x60;suggested_stay&#x60; when Google suggests other dates. &#x60;sort_by&#x60;, &#x60;min_price&#x60;/&#x60;max_price&#x60; and &#x60;hotel_class&#x60; filter and order the list the way Google Hotels&#39; own filters do; rates come in &#x60;currency&#x60;. A value Google cannot apply is a 422.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Location or hotel name
val checkIn : kotlin.String = checkIn_example // kotlin.String | YYYY-MM-DD
val checkOut : kotlin.String = checkOut_example // kotlin.String | YYYY-MM-DD
val adults : kotlin.Long = 789 // kotlin.Long | 
val children : kotlin.Long = 789 // kotlin.Long | 
val currency : kotlin.String = currency_example // kotlin.String | ISO 4217 code the rates are given in, any currency Google Hotels offers (USD, EUR, GBP, JPY, ...); another code is a 422
val gl : kotlin.String = gl_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | Language code
val sortBy : kotlin.String = sortBy_example // kotlin.String | Order of the results, as Google Hotels' Sort by menu: relevance (default), lowest price, highest rating, most reviewed
val minPrice : kotlin.Long = 789 // kotlin.Long | Lowest nightly rate to keep, in whole units of `currency`
val maxPrice : kotlin.Long = 789 // kotlin.Long | Highest nightly rate to keep, in whole units of `currency`; not below min_price
val hotelClass : kotlin.String = hotelClass_example // kotlin.String | Star classes to keep, 2 to 5: one (`4`) or a comma-separated list (`4,5`)
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchHotels(q, checkIn, checkOut, adults, children, currency, gl, hl, sortBy, minPrice, maxPrice, hotelClass, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchHotels")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchHotels")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Location or hotel name | |
| **checkIn** | **kotlin.String**| YYYY-MM-DD | |
| **checkOut** | **kotlin.String**| YYYY-MM-DD | |
| **adults** | **kotlin.Long**|  | [optional] [default to 2L] |
| **children** | **kotlin.Long**|  | [optional] [default to 0L] |
| **currency** | **kotlin.String**| ISO 4217 code the rates are given in, any currency Google Hotels offers (USD, EUR, GBP, JPY, ...); another code is a 422 | [optional] [default to &quot;USD&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **sortBy** | **kotlin.String**| Order of the results, as Google Hotels&#39; Sort by menu: relevance (default), lowest price, highest rating, most reviewed | [optional] [enum: relevance, price_low, rating_high, most_reviewed] |
| **minPrice** | **kotlin.Long**| Lowest nightly rate to keep, in whole units of &#x60;currency&#x60; | [optional] |
| **maxPrice** | **kotlin.Long**| Highest nightly rate to keep, in whole units of &#x60;currency&#x60;; not below min_price | [optional] |
| **hotelClass** | **kotlin.String**| Star classes to keep, 2 to 5: one (&#x60;4&#x60;) or a comma-separated list (&#x60;4,5&#x60;) | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchPatents"></a>
# **googleSearchPatents**
> kotlin.Any googleSearchPatents(q, page, num, sort, inventor, assignee, country, language, status, patentType, before, after, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search patents

Search Google Patents. A malformed &#x60;before&#x60;/&#x60;after&#x60; date is a 422.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Search query (Boolean logic supported)
val page : kotlin.Long = 789 // kotlin.Long | 
val num : kotlin.Long = 789 // kotlin.Long | 
val sort : kotlin.String = sort_example // kotlin.String | 'new' or 'old'
val inventor : kotlin.String = inventor_example // kotlin.String | Inventor name(s), comma-separated
val assignee : kotlin.String = assignee_example // kotlin.String | Assignee / company name(s), comma-separated
val country : kotlin.String = country_example // kotlin.String | Country code(s), comma-separated (US, EP, WO, …)
val language : kotlin.String = language_example // kotlin.String | Patent language: ENGLISH, GERMAN, CHINESE, FRENCH, JAPANESE, KOREAN, SPANISH
val status : kotlin.String = status_example // kotlin.String | GRANT or APPLICATION
val patentType : kotlin.String = patentType_example // kotlin.String | PATENT or DESIGN
val before : kotlin.String = before_example // kotlin.String | Before date: YYYYMMDD (the priority date), or prefixed with priority:, filing: or publication:, e.g. publication:20200101
val after : kotlin.String = after_example // kotlin.String | After date: YYYYMMDD (the priority date), or prefixed with priority:, filing: or publication:, e.g. publication:20200101
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchPatents(q, page, num, sort, inventor, assignee, country, language, status, patentType, before, after, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchPatents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchPatents")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Search query (Boolean logic supported) | |
| **page** | **kotlin.Long**|  | [optional] [default to 0L] |
| **num** | **kotlin.Long**|  | [optional] [default to 10L] |
| **sort** | **kotlin.String**| &#39;new&#39; or &#39;old&#39; | [optional] |
| **inventor** | **kotlin.String**| Inventor name(s), comma-separated | [optional] |
| **assignee** | **kotlin.String**| Assignee / company name(s), comma-separated | [optional] |
| **country** | **kotlin.String**| Country code(s), comma-separated (US, EP, WO, …) | [optional] |
| **language** | **kotlin.String**| Patent language: ENGLISH, GERMAN, CHINESE, FRENCH, JAPANESE, KOREAN, SPANISH | [optional] |
| **status** | **kotlin.String**| GRANT or APPLICATION | [optional] |
| **patentType** | **kotlin.String**| PATENT or DESIGN | [optional] |
| **before** | **kotlin.String**| Before date: YYYYMMDD (the priority date), or prefixed with priority:, filing: or publication:, e.g. publication:20200101 | [optional] |
| **after** | **kotlin.String**| After date: YYYYMMDD (the priority date), or prefixed with priority:, filing: or publication:, e.g. publication:20200101 | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchProducts"></a>
# **googleSearchProducts**
> kotlin.Any googleSearchProducts(q, gl, minPrice, maxPrice, sortBy, hl, domain, lr, page, start, freeShipping, onSale, includeAds, safe, nfpr, tbs, shoprs, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search products

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Product search query
val gl : kotlin.String = gl_example // kotlin.String | 
val minPrice : kotlin.Long = 789 // kotlin.Long | Minimum price
val maxPrice : kotlin.Long = 789 // kotlin.Long | Maximum price; below `min_price` is a 422
val sortBy : kotlin.String = sortBy_example // kotlin.String | price_low | price_high | rating
val hl : kotlin.String = hl_example // kotlin.String | Language of the results.
val domain : kotlin.String = domain_example // kotlin.String | Google domain to search.
val lr : kotlin.String = lr_example // kotlin.String | Only results in these languages, e.g. `lang_en`.
val page : kotlin.Long = 789 // kotlin.Long | Page number, starting at 0.
val start : kotlin.Long = 789 // kotlin.Long | Number of results to skip.
val freeShipping : kotlin.Boolean = true // kotlin.Boolean | Only products with free shipping.
val onSale : kotlin.Boolean = true // kotlin.Boolean | Only products on sale.
val includeAds : kotlin.Boolean = true // kotlin.Boolean | When the results page has no sponsored products, read them from Google's ad preview for the same search and country. ads_status then says present, absent (Google sent the preview and it had none) or unavailable (a retry may return them). Adds a few seconds when the preview is needed. First page only.
val safe : kotlin.String = safe_example // kotlin.String | SafeSearch: `active` or `off`.
val nfpr : kotlin.Long = 789 // kotlin.Long | `1` turns off results for a corrected spelling.
val tbs : kotlin.String = tbs_example // kotlin.String | Google's own advanced filter string.
val shoprs : kotlin.String = shoprs_example // kotlin.String | Google's own token for a set of filters, from a filter link.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchProducts(q, gl, minPrice, maxPrice, sortBy, hl, domain, lr, page, start, freeShipping, onSale, includeAds, safe, nfpr, tbs, shoprs, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchProducts")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchProducts")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Product search query | |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;us&quot;] |
| **minPrice** | **kotlin.Long**| Minimum price | [optional] |
| **maxPrice** | **kotlin.Long**| Maximum price; below &#x60;min_price&#x60; is a 422 | [optional] |
| **sortBy** | **kotlin.String**| price_low | price_high | rating | [optional] |
| **hl** | **kotlin.String**| Language of the results. | [optional] [default to &quot;en&quot;] |
| **domain** | **kotlin.String**| Google domain to search. | [optional] [default to &quot;google.com&quot;] |
| **lr** | **kotlin.String**| Only results in these languages, e.g. &#x60;lang_en&#x60;. | [optional] |
| **page** | **kotlin.Long**| Page number, starting at 0. | [optional] |
| **start** | **kotlin.Long**| Number of results to skip. | [optional] |
| **freeShipping** | **kotlin.Boolean**| Only products with free shipping. | [optional] [default to false] |
| **onSale** | **kotlin.Boolean**| Only products on sale. | [optional] [default to false] |
| **includeAds** | **kotlin.Boolean**| When the results page has no sponsored products, read them from Google&#39;s ad preview for the same search and country. ads_status then says present, absent (Google sent the preview and it had none) or unavailable (a retry may return them). Adds a few seconds when the preview is needed. First page only. | [optional] [default to false] |
| **safe** | **kotlin.String**| SafeSearch: &#x60;active&#x60; or &#x60;off&#x60;. | [optional] [default to &quot;off&quot;] |
| **nfpr** | **kotlin.Long**| &#x60;1&#x60; turns off results for a corrected spelling. | [optional] [default to 0L] |
| **tbs** | **kotlin.String**| Google&#39;s own advanced filter string. | [optional] |
| **shoprs** | **kotlin.String**| Google&#39;s own token for a set of filters, from a filter link. | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleSearchScholarAuthorProfiles"></a>
# **googleSearchScholarAuthorProfiles**
> kotlin.Any googleSearchScholarAuthorProfiles(mauthors, hl, afterAuthor, beforeAuthor, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search Scholar author profiles

Search Google Scholar for author profiles by name. No matching profile is a 404.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val mauthors : kotlin.String = mauthors_example // kotlin.String | Author name query (e.g. 'Geoffrey Hinton')
val hl : kotlin.String = hl_example // kotlin.String | Language code
val afterAuthor : kotlin.String = afterAuthor_example // kotlin.String | Next-page token from a previous response
val beforeAuthor : kotlin.String = beforeAuthor_example // kotlin.String | Previous-page token from a previous response
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleSearchScholarAuthorProfiles(mauthors, hl, afterAuthor, beforeAuthor, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleSearchScholarAuthorProfiles")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleSearchScholarAuthorProfiles")
    e.printStackTrace()
}
```

### Parameters
| **mauthors** | **kotlin.String**| Author name query (e.g. &#39;Geoffrey Hinton&#39;) | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en&quot;] |
| **afterAuthor** | **kotlin.String**| Next-page token from a previous response | [optional] |
| **beforeAuthor** | **kotlin.String**| Previous-page token from a previous response | [optional] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleTrendingNews"></a>
# **googleTrendingNews**
> kotlin.Any googleTrendingNews(hl, gl, maxResults, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Trending news

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val hl : kotlin.String = hl_example // kotlin.String | 
val gl : kotlin.String = gl_example // kotlin.String | 
val maxResults : kotlin.Long = 789 // kotlin.Long | 
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleTrendingNews(hl, gl, maxResults, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleTrendingNews")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleTrendingNews")
    e.printStackTrace()
}
```

### Parameters
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en&quot;] |
| **gl** | **kotlin.String**|  | [optional] [default to &quot;US&quot;] |
| **maxResults** | **kotlin.Long**|  | [optional] [default to 10L] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleTrendingNow"></a>
# **googleTrendingNow**
> kotlin.Any googleTrendingNow(geo, hours, category, status, sort, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Trending now

Searches trending right now in a country, with the filters of Google Trends.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val geo : kotlin.String = geo_example // kotlin.String | Country code (e.g. `US`, `LT`, `GB`).
val hours : kotlin.Long = 789 // kotlin.Long | Look-back window in hours. Google's UI supports 4, 24, 48, 168. Passed to Google, which currently ignores this filter.
val category : kotlin.String = category_example // kotlin.String | Category filter. Accepts Google's letter codes (`b` business, `e` entertainment, `m` health, `t` sci/tech, `s` sports, `h` top stories) or the friendly aliases (`business`, `entertainment`, `health`, `sci_tech`/`technology`, `sports`, `top_stories`). `all` (default) returns every category.
val status : kotlin.String = status_example // kotlin.String | Trend state. `active` keeps only entries with a non-zero search volume (still surging); `all` (default) returns every entry including ended ones.
val sort : kotlin.String = sort_example // kotlin.String | Sort order. `relevance` (default) keeps Google's ordering; `search_volume` orders by parsed traffic descending; `title` sorts alphabetically; `recency` falls back to relevance when the feed omits publication timestamps.
val hl : kotlin.String = hl_example // kotlin.String | Language code.
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleTrendingNow(geo, hours, category, status, sort, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleTrendingNow")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleTrendingNow")
    e.printStackTrace()
}
```

### Parameters
| **geo** | **kotlin.String**| Country code (e.g. &#x60;US&#x60;, &#x60;LT&#x60;, &#x60;GB&#x60;). | [optional] [default to &quot;US&quot;] |
| **hours** | **kotlin.Long**| Look-back window in hours. Google&#39;s UI supports 4, 24, 48, 168. Passed to Google, which currently ignores this filter. | [optional] [default to 24L] |
| **category** | **kotlin.String**| Category filter. Accepts Google&#39;s letter codes (&#x60;b&#x60; business, &#x60;e&#x60; entertainment, &#x60;m&#x60; health, &#x60;t&#x60; sci/tech, &#x60;s&#x60; sports, &#x60;h&#x60; top stories) or the friendly aliases (&#x60;business&#x60;, &#x60;entertainment&#x60;, &#x60;health&#x60;, &#x60;sci_tech&#x60;/&#x60;technology&#x60;, &#x60;sports&#x60;, &#x60;top_stories&#x60;). &#x60;all&#x60; (default) returns every category. | [optional] [default to &quot;all&quot;] |
| **status** | **kotlin.String**| Trend state. &#x60;active&#x60; keeps only entries with a non-zero search volume (still surging); &#x60;all&#x60; (default) returns every entry including ended ones. | [optional] [default to all] [enum: all, active] |
| **sort** | **kotlin.String**| Sort order. &#x60;relevance&#x60; (default) keeps Google&#39;s ordering; &#x60;search_volume&#x60; orders by parsed traffic descending; &#x60;title&#x60; sorts alphabetically; &#x60;recency&#x60; falls back to relevance when the feed omits publication timestamps. | [optional] [default to relevance] [enum: relevance, search_volume, title, recency] |
| **hl** | **kotlin.String**| Language code. | [optional] [default to &quot;en-US&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleTrendingSearches"></a>
# **googleTrendingSearches**
> kotlin.Any googleTrendingSearches(geo, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Trending searches

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val geo : kotlin.String = geo_example // kotlin.String | 
val hl : kotlin.String = hl_example // kotlin.String | 
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleTrendingSearches(geo, hl, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleTrendingSearches")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleTrendingSearches")
    e.printStackTrace()
}
```

### Parameters
| **geo** | **kotlin.String**|  | [optional] [default to &quot;US&quot;] |
| **hl** | **kotlin.String**|  | [optional] [default to &quot;en-US&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="googleTrendsTopicAutocomplete"></a>
# **googleTrendsTopicAutocomplete**
> kotlin.Any googleTrendsTopicAutocomplete(q, hl, tz, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Trends topic autocomplete

Return categorized Knowledge Graph topic entities (mid, type) for a query.

### Example
```kotlin
// Import classes:
//import com.scrapebadger.client.infrastructure.*
//import com.scrapebadger.client.models.*

val apiInstance = GoogleApi()
val q : kotlin.String = q_example // kotlin.String | Query prefix to resolve into Trends topics
val hl : kotlin.String = hl_example // kotlin.String | Language code
val tz : kotlin.String = tz_example // kotlin.String | Timezone offset in minutes
val prefer : kotlin.String = respond-async, wait=25 // kotlin.String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
val xCallbackURL : java.net.URI = xCallbackURL_example // java.net.URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
val async : kotlin.Boolean = true // kotlin.Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
val asyncWait : kotlin.Long = 789 // kotlin.Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
val callbackUrl : java.net.URI = callbackUrl_example // java.net.URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
val idempotencyKey2 : kotlin.String = idempotencyKey_example // kotlin.String | Query form of `Idempotency-Key`. Not sent to the scraper.
try {
    val result : kotlin.Any = apiInstance.googleTrendsTopicAutocomplete(q, hl, tz, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling GoogleApi#googleTrendsTopicAutocomplete")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling GoogleApi#googleTrendsTopicAutocomplete")
    e.printStackTrace()
}
```

### Parameters
| **q** | **kotlin.String**| Query prefix to resolve into Trends topics | |
| **hl** | **kotlin.String**| Language code | [optional] [default to &quot;en-US&quot;] |
| **tz** | **kotlin.String**| Timezone offset in minutes | [optional] [default to &quot;0&quot;] |
| **prefer** | **kotlin.String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **java.net.URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **kotlin.String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **kotlin.Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **kotlin.Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **java.net.URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey2** | **kotlin.String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**kotlin.Any**](kotlin.Any.md)

### Authorization


Configure ApiKeyAuth:
    ApiClient.apiKey["X-API-Key"] = ""
    ApiClient.apiKeyPrefix["X-API-Key"] = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

