

# Project


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique project identifier |  |
|**name** | **String** | Project name |  |
|**domain** | **URI** | Website domain URL |  |
|**userId** | **String** | User who owns the project |  |
|**prompt** | **String** | Natural language prompt for crawling |  [optional] |
|**searchQuery** | **String** | Search query for targeted crawling |  [optional] |
|**sitemapMode** | [**SitemapModeEnum**](#SitemapModeEnum) | How to handle sitemaps |  [optional] |
|**includeSubdomains** | **Boolean** | Whether to include subdomains |  [optional] |
|**ignoreQueryParams** | **Boolean** | Whether to ignore URL query parameters |  [optional] |
|**maxDiscoveryDepth** | **Integer** | Maximum crawl depth |  [optional] |
|**excludePaths** | **List&lt;String&gt;** | Paths to exclude from crawling |  [optional] |
|**includePaths** | **List&lt;String&gt;** | Specific paths to include |  [optional] |
|**crawlEntireDomain** | **Boolean** | Whether to crawl the entire domain |  [optional] |
|**allowExternalLinks** | **Boolean** | Whether to allow external links |  [optional] |
|**maxPages** | **Integer** | Maximum number of pages to crawl |  [optional] |
|**crawlDelay** | **Integer** | Delay between crawl requests (ms) |  [optional] |
|**crawlMaxConcurrency** | **Integer** | Maximum concurrent crawl requests |  [optional] |
|**onlyMainContent** | **Boolean** | Whether to extract only main content |  [optional] |
|**customHeaders** | **Map&lt;String, String&gt;** | Custom headers for crawling |  [optional] |
|**waitFor** | **Integer** | Wait time for page load (ms) |  [optional] |
|**blockAds** | **Boolean** | Whether to block ads |  [optional] |
|**proxyMode** | [**ProxyModeEnum**](#ProxyModeEnum) | Proxy mode for crawling |  [optional] |
|**useReranking** | **Boolean** | Whether to use AI reranking |  [optional] |
|**enableChangeTracking** | **Boolean** | Whether to enable change tracking |  [optional] |
|**createdAt** | **OffsetDateTime** | Project creation timestamp |  |
|**updatedAt** | **OffsetDateTime** | Last update timestamp |  |
|**count** | [**ProjectCount**](ProjectCount.md) |  |  [optional] |



## Enum: SitemapModeEnum

| Name | Value |
|---- | -----|
| INCLUDE | &quot;include&quot; |
| EXCLUDE | &quot;exclude&quot; |
| ONLY | &quot;only&quot; |



## Enum: ProxyModeEnum

| Name | Value |
|---- | -----|
| AUTO | &quot;auto&quot; |
| RESIDENTIAL | &quot;residential&quot; |
| DATACENTER | &quot;datacenter&quot; |



