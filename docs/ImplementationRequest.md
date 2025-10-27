

# ImplementationRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**suggestionIds** | **List&lt;String&gt;** | Array of suggestion IDs to implement |  |
|**platform** | [**PlatformEnum**](#PlatformEnum) | Platform type |  |
|**credentials** | [**CustomCredentials**](CustomCredentials.md) |  |  |
|**skipContentVerification** | **Boolean** | Skip content change detection |  [optional] |
|**implementationMethod** | [**ImplementationMethodEnum**](#ImplementationMethodEnum) | Implementation method |  [optional] |



## Enum: PlatformEnum

| Name | Value |
|---- | -----|
| CUSTOM | &quot;custom&quot; |



## Enum: ImplementationMethodEnum

| Name | Value |
|---- | -----|
| API | &quot;api&quot; |
| MANUAL | &quot;manual&quot; |



