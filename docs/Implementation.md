

# Implementation


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique implementation identifier |  |
|**status** | [**StatusEnum**](#StatusEnum) | Implementation status |  |
|**platform** | [**PlatformEnum**](#PlatformEnum) | Platform used |  |
|**implementationMethod** | [**ImplementationMethodEnum**](#ImplementationMethodEnum) | Implementation method |  [optional] |
|**creditsUsed** | **BigDecimal** | Credits consumed |  |
|**createdAt** | **OffsetDateTime** | Implementation start timestamp |  |
|**completedAt** | **OffsetDateTime** | Implementation completion timestamp |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | Platform-specific metadata |  [optional] |
|**suggestion** | [**Suggestion**](Suggestion.md) |  |  |
|**rollbacks** | [**List&lt;Rollback&gt;**](Rollback.md) | Rollback history |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| IN_PROGRESS | &quot;in_progress&quot; |
| SUCCESS | &quot;success&quot; |
| FAILED | &quot;failed&quot; |
| ROLLED_BACK | &quot;rolled_back&quot; |



## Enum: PlatformEnum

| Name | Value |
|---- | -----|
| CUSTOM | &quot;custom&quot; |



## Enum: ImplementationMethodEnum

| Name | Value |
|---- | -----|
| API | &quot;api&quot; |
| MANUAL | &quot;manual&quot; |



