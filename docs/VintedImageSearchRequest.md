
# VintedImageSearchRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **imageUrl** | **kotlin.String** | Public HTTP(S) image URL. Supply exactly one of image_url or image_base64. |  [optional] |
| **imageBase64** | **kotlin.String** | JPEG, PNG or WebP, at most 5 MiB decoded. Bare base64 or a data:image/...;base64 URL. |  [optional] |
| **market** | **kotlin.String** | Vinted market code; uk aliases gb |  [optional] |
| **page** | **kotlin.Long** |  |  [optional] |
| **perPage** | **kotlin.Long** |  |  [optional] |
| **priceFrom** | **kotlin.Double** |  |  [optional] |
| **priceTo** | **kotlin.Double** |  |  [optional] |
| **brandIds** | **kotlin.String** | Comma-separated brand IDs |  [optional] |
| **catalogIds** | **kotlin.String** | Comma-separated category IDs |  [optional] |
| **colorIds** | **kotlin.String** | Comma-separated color IDs |  [optional] |
| **sizeIds** | **kotlin.String** | Comma-separated size IDs |  [optional] |
| **materialIds** | **kotlin.String** | Comma-separated material IDs |  [optional] |
| **statusIds** | **kotlin.String** | Comma-separated condition IDs |  [optional] |
| **time** | **kotlin.Long** | Pagination time from the preceding page |  [optional] |
| **searchSessionId** | **kotlin.String** | Reuse across pages of one search |  [optional] |



