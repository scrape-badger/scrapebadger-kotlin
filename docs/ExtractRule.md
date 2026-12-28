
# ExtractRule

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **selector** | **kotlin.String** | CSS or XPath selector. |  |
| **type** | [**inline**](#Type) | Selector language; inferred from the selector when unset. |  [optional] |
| **all** | **kotlin.Boolean** | Return every match as a list, not just the first. |  [optional] |
| **output** | [**inline**](#Output) | An element&#39;s text content, or its outer HTML. |  [optional] |


<a id="Type"></a>
## Enum: type
| Name | Value |
| ---- | ----- |
| type | css, xpath |


<a id="Output"></a>
## Enum: output
| Name | Value |
| ---- | ----- |
| output | text, html |



