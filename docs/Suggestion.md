

# Suggestion


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique suggestion identifier |  |
|**projectId** | **String** | Project identifier |  |
|**status** | [**StatusEnum**](#StatusEnum) | Suggestion status |  |
|**relevanceScore** | **BigDecimal** | AI-calculated relevance score (0-1) |  |
|**anchorText** | **String** | Suggested anchor text |  |
|**context** | **String** | Context where the link should be placed |  [optional] |
|**sourcePage** | [**PageInfo**](PageInfo.md) |  |  |
|**targetPage** | [**PageInfo**](PageInfo.md) |  |  |
|**reasoning** | **String** | AI reasoning for the suggestion |  [optional] |
|**createdAt** | **OffsetDateTime** | Suggestion creation timestamp |  |
|**updatedAt** | **OffsetDateTime** | Last update timestamp |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| APPROVED | &quot;approved&quot; |
| REJECTED | &quot;rejected&quot; |
| IMPLEMENTED | &quot;implemented&quot; |



