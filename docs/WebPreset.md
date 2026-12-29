
# WebPreset

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **host** | **kotlin.String** | The host the preset is for. |  |
| **mode** | [**inline**](#Mode) | none: no preset. recommended: your own parameters win over it. enforced: the settings in locked always apply. |  |
| **locked** | [**inline**](#kotlin.collections.List&lt;Locked&gt;) | The groups of settings a request cannot change on this host. |  |
| **preset** | [**WebPresetSettings**](WebPresetSettings.md) | The recommended settings, or null when there is no preset. |  |
| **successRate** | **kotlin.Double** | Share of recent requests with this preset that returned the page (0 to 1), or null when there were too few. |  |
| **requests** | **kotlin.Long** | How many recent requests success_rate is over; 0 when it is null. |  |
| **rendering** | [**WebPresetSettings**](WebPresetSettings.md) | What a request that renders runs on instead, on a host whose preset is a plain request; null when nothing special is known. |  [optional] |


<a id="Mode"></a>
## Enum: mode
| Name | Value |
| ---- | ----- |
| mode | none, recommended, enforced |


<a id="kotlin.collections.List<Locked>"></a>
## Enum: locked
| Name | Value |
| ---- | ----- |
| locked | engine, proxy, country, headers |



