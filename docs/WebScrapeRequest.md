
# WebScrapeRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | **kotlin.String** | The URL to scrape. Must be a valid HTTP or HTTPS URL. |  |
| **method** | [**inline**](#Method) | HTTP method. POST/PUT/PATCH require request_body. Default: GET. |  [optional] |
| **requestBody** | **kotlin.String** | Raw body for POST/PUT/PATCH, as a string. There is no form_data parameter — set content_type to match. |  [optional] |
| **contentType** | **kotlin.String** | Content-Type for request_body. Defaults to application/json when a body is present. |  [optional] |
| **proxyTier** | [**inline**](#ProxyTier) | Proxy pool to route through: simple &#x3D; standard shared pool (cheapest, fewest guarantees about IP type), premium &#x3D; residential IPs, ultra &#x3D; residential IPs from our highest-trust providers. Its surcharge is added to EVERY request: simple +1, premium +3, ultra +8 credits. Default: simple. |  [optional] |
| **evalJs** | **kotlin.String** | JavaScript evaluated in the loaded page after navigation and waits; its return value replaces the page HTML in content. Browser engines only. Blocking is judged on the page as the script left it (a challenge page is a 422 blocking_page_detected); with wait_for set it runs only once the selector appeared; one that does not finish in the time the render has left fails with 422 eval_js_timeout. Nothing is charged for any of these. Use it to read what the HTML does not carry, e.g. document.cookie (non-HttpOnly cookies only, and anti-bot cookies are bound to the IP and TLS fingerprint that minted them). |  [optional] |
| **engine** | [**inline**](#Engine) | Scraping engine tier to use. Default: auto. |  [optional] |
| **format** | [**inline**](#Format) | Output format for the scraped content. Default: html. |  [optional] |
| **renderJs** | **kotlin.Boolean** | Render the page in a browser. Default: false. |  [optional] |
| **waitFor** | **kotlin.String** | CSS selector or XPath to wait for before extracting. |  [optional] |
| **waitTimeout** | **kotlin.Long** | Max wait time in ms for wait_for selector. Default: 30000. |  [optional] |
| **waitAfterLoad** | **kotlin.Long** | Additional ms to wait after page load. |  [optional] |
| **jsScenario** | **kotlin.collections.List&lt;kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;&gt;** | Browser actions to perform before extracting. |  [optional] |
| **sessionId** | **kotlin.String** | Your name for a browsing session: requests with the same session_id share one exit IP, fingerprint, cookies and browser storage. Scoped to your API key; lasts 30 minutes after its last successful request; a blocked IP moves the session to a new one. |  [optional] |
| **retryCount** | **kotlin.Long** | Max retry attempts on blocking detection. Default: 3. |  [optional] |
| **retryOnBlock** | **kotlin.Boolean** | Auto-retry on blocking page detection. Default: true. |  [optional] |
| **country** | **kotlin.String** | ISO 3166-1 alpha-2 country code for the proxy exit; the request goes out from an IP in that country (default US). Any alpha-2 code is accepted, with no allow-list. Targeting is country-level, not city-level. If no exit is available in that country the scrape fails (HTTP 200, success&#x3D;false, error&#x3D;fetch_failed) and is not billed; it never falls back to another country. A host whose preset enforces a country keeps it; the response&#39;s preset.used.country is the country used. Measured coverage per proxy tier: https://docs.scrapebadger.com/web-scraping/proxy-countries |  [optional] |
| **customHeaders** | **kotlin.collections.Map&lt;kotlin.String, kotlin.String&gt;** | Additional HTTP headers for the target request. |  [optional] |
| **screenshot** | **kotlin.Boolean** | Capture a full-page PNG screenshot. Default: false. |  [optional] |
| **video** | **kotlin.Boolean** | Record browser session as animated GIF. No extra charge. Default: false. |  [optional] |
| **antiBot** | **kotlin.Boolean** | Attempt anti-bot bypass when blocking detected. Default: false. |  [optional] |
| **escalate** | **kotlin.Boolean** | Allow auto-escalation to stronger engines. Default: false. |  [optional] |
| **maxCost** | **kotlin.Long** | Maximum credits budget for this request. |  [optional] |
| **aiExtract** | **kotlin.Boolean** | Run AI extraction on scraped content. Default: false. |  [optional] |
| **aiPrompt** | **kotlin.String** | Natural language instruction for AI extraction. |  [optional] |
| **waitUntil** | [**inline**](#WaitUntil) | Browser rendering only (set render_js: true): the page event to wait for before reading the page. networkidle waits until the page has made no network request for 500 ms, for pages that load their content late; it is the slowest. Default: domcontentloaded. |  [optional] |
| **followRedirects** | **kotlin.Boolean** | false returns the target&#39;s first answer (a 301 or 302 with its Location header) instead of following it. It is always an HTTP fetch, so it cannot be combined with render_js or other browser options. Default: true. |  [optional] |
| **blockDetection** | **kotlin.Boolean** | false returns whatever the target answered, including a page that looks blocked or empty, as a normal billed result. Use it for a site whose real pages are mistaken for a block. Default: true. |  [optional] |
| **preset** | [**inline**](#Preset) | How to use the host&#39;s preset, the settings we found to work best there (GET /v1/web/presets/{host} shows them). auto: parameters you set to something other than their default win, the preset fills in the rest. prefer: the preset wins over your engine, render_js, proxy_tier, country and headers. off: only your own parameters. On a host whose preset is enforced the enforced settings always apply; the response&#39;s preset.ignored lists the parameters that were not used. Default: auto. |  [optional] |


<a id="Method"></a>
## Enum: method
| Name | Value |
| ---- | ----- |
| method | GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS |


<a id="ProxyTier"></a>
## Enum: proxy_tier
| Name | Value |
| ---- | ----- |
| proxyTier | simple, premium, ultra |


<a id="Engine"></a>
## Enum: engine
| Name | Value |
| ---- | ----- |
| engine | auto, browser |


<a id="Format"></a>
## Enum: format
| Name | Value |
| ---- | ----- |
| format | html, markdown, text |


<a id="WaitUntil"></a>
## Enum: wait_until
| Name | Value |
| ---- | ----- |
| waitUntil | commit, domcontentloaded, load, networkidle |


<a id="Preset"></a>
## Enum: preset
| Name | Value |
| ---- | ----- |
| preset | auto, prefer, off |



