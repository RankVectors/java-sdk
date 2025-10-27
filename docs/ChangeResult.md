

# ChangeResult


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**pageUrl** | **URI** | URL of the page |  |
|**changeStatus** | [**ChangeStatusEnum**](#ChangeStatusEnum) | Change status |  |
|**visibility** | [**VisibilityEnum**](#VisibilityEnum) | Page visibility |  |
|**previousScrapeAt** | **OffsetDateTime** | Previous scrape timestamp |  [optional] |



## Enum: ChangeStatusEnum

| Name | Value |
|---- | -----|
| SAME | &quot;same&quot; |
| CHANGED | &quot;changed&quot; |
| NOT_FOUND | &quot;not_found&quot; |



## Enum: VisibilityEnum

| Name | Value |
|---- | -----|
| VISIBLE | &quot;visible&quot; |
| HIDDEN | &quot;hidden&quot; |
| ERROR | &quot;error&quot; |



