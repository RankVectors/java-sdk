# SuggestionsApi

All URIs are relative to *https://api.rankvectors.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**generateSuggestions**](SuggestionsApi.md#generateSuggestions) | **POST** /api/projects/{projectId}/suggestions | Generate link suggestions |
| [**getSuggestions**](SuggestionsApi.md#getSuggestions) | **GET** /api/projects/{projectId}/suggestions | Get link suggestions |
| [**updateSuggestion**](SuggestionsApi.md#updateSuggestion) | **PATCH** /api/projects/{projectId}/suggestions/{suggestionId} | Update suggestion status |


<a id="generateSuggestions"></a>
# **generateSuggestions**
> GenerateSuggestions200Response generateSuggestions(projectId, generateSuggestionsRequest)

Generate link suggestions

Generate new AI-powered link suggestions for a project

### Example
```java
// Import classes:
import com.rankvectors.ApiClient;
import com.rankvectors.ApiException;
import com.rankvectors.Configuration;
import com.rankvectors.auth.*;
import com.rankvectors.models.*;
import com.rankvectors.api.SuggestionsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.rankvectors.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    SuggestionsApi apiInstance = new SuggestionsApi(defaultClient);
    String projectId = "proj-123"; // String | Unique identifier for the project
    GenerateSuggestionsRequest generateSuggestionsRequest = new GenerateSuggestionsRequest(); // GenerateSuggestionsRequest | 
    try {
      GenerateSuggestions200Response result = apiInstance.generateSuggestions(projectId, generateSuggestionsRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SuggestionsApi#generateSuggestions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | **String**| Unique identifier for the project | |
| **generateSuggestionsRequest** | [**GenerateSuggestionsRequest**](GenerateSuggestionsRequest.md)|  | [optional] |

### Return type

[**GenerateSuggestions200Response**](GenerateSuggestions200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Suggestions generated successfully |  -  |
| **401** | Unauthorized - missing or invalid API key |  -  |
| **403** | Forbidden - access denied to resource |  -  |
| **404** | Not found - resource doesn&#39;t exist |  -  |
| **500** | Internal server error |  -  |

<a id="getSuggestions"></a>
# **getSuggestions**
> List&lt;Suggestion&gt; getSuggestions(projectId, status)

Get link suggestions

Get AI-generated link suggestions for a project

### Example
```java
// Import classes:
import com.rankvectors.ApiClient;
import com.rankvectors.ApiException;
import com.rankvectors.Configuration;
import com.rankvectors.auth.*;
import com.rankvectors.models.*;
import com.rankvectors.api.SuggestionsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.rankvectors.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    SuggestionsApi apiInstance = new SuggestionsApi(defaultClient);
    String projectId = "proj-123"; // String | Unique identifier for the project
    String status = "pending"; // String | Filter suggestions by status
    try {
      List<Suggestion> result = apiInstance.getSuggestions(projectId, status);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SuggestionsApi#getSuggestions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | **String**| Unique identifier for the project | |
| **status** | **String**| Filter suggestions by status | [optional] [enum: pending, approved, rejected, implemented] |

### Return type

[**List&lt;Suggestion&gt;**](Suggestion.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of link suggestions |  -  |
| **401** | Unauthorized - missing or invalid API key |  -  |
| **403** | Forbidden - access denied to resource |  -  |
| **404** | Not found - resource doesn&#39;t exist |  -  |
| **500** | Internal server error |  -  |

<a id="updateSuggestion"></a>
# **updateSuggestion**
> Suggestion updateSuggestion(projectId, suggestionId, updateSuggestionRequest)

Update suggestion status

Update the status of a link suggestion

### Example
```java
// Import classes:
import com.rankvectors.ApiClient;
import com.rankvectors.ApiException;
import com.rankvectors.Configuration;
import com.rankvectors.auth.*;
import com.rankvectors.models.*;
import com.rankvectors.api.SuggestionsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.rankvectors.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    SuggestionsApi apiInstance = new SuggestionsApi(defaultClient);
    String projectId = "proj-123"; // String | Unique identifier for the project
    String suggestionId = "sugg-123"; // String | Unique identifier for the suggestion
    UpdateSuggestionRequest updateSuggestionRequest = new UpdateSuggestionRequest(); // UpdateSuggestionRequest | 
    try {
      Suggestion result = apiInstance.updateSuggestion(projectId, suggestionId, updateSuggestionRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SuggestionsApi#updateSuggestion");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **projectId** | **String**| Unique identifier for the project | |
| **suggestionId** | **String**| Unique identifier for the suggestion | |
| **updateSuggestionRequest** | [**UpdateSuggestionRequest**](UpdateSuggestionRequest.md)|  | |

### Return type

[**Suggestion**](Suggestion.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Suggestion updated successfully |  -  |
| **400** | Bad request - invalid parameters |  -  |
| **401** | Unauthorized - missing or invalid API key |  -  |
| **403** | Forbidden - access denied to resource |  -  |
| **404** | Not found - resource doesn&#39;t exist |  -  |
| **500** | Internal server error |  -  |

