

# Crawl


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique crawl identifier |  |
|**projectId** | **String** | Project identifier |  |
|**status** | [**StatusEnum**](#StatusEnum) | Crawl status |  |
|**startedAt** | **OffsetDateTime** | Crawl start timestamp |  |
|**completedAt** | **OffsetDateTime** | Crawl completion timestamp |  [optional] |
|**pagesCrawled** | **Integer** | Number of pages crawled |  [optional] |
|**errorMessage** | **String** | Error message if crawl failed |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| IN_PROGRESS | &quot;in_progress&quot; |
| COMPLETED | &quot;completed&quot; |
| FAILED | &quot;failed&quot; |



