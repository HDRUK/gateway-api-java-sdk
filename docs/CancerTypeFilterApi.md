# CancerTypeFilterApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createCancerTypeFilter**](CancerTypeFilterApi.md#createCancerTypeFilter) | **POST** /api/v1/cancer_type_filters | Create a cancer type filter |
| [**deleteCancerTypeFilter**](CancerTypeFilterApi.md#deleteCancerTypeFilter) | **DELETE** /api/v1/cancer_type_filters/{filter_id} | Delete a cancer type filter |
| [**getCancerTypeFilter**](CancerTypeFilterApi.md#getCancerTypeFilter) | **GET** /api/v1/cancer_type_filters/{filter_id} | Get a single cancer type filter |
| [**getCancerTypeFilters**](CancerTypeFilterApi.md#getCancerTypeFilters) | **GET** /api/v1/cancer_type_filters | Get all cancer type filters |
| [**updateCancerTypeFilter**](CancerTypeFilterApi.md#updateCancerTypeFilter) | **PUT** /api/v1/cancer_type_filters/{filter_id} | Replace a cancer type filter |


<a id="createCancerTypeFilter"></a>
# **createCancerTypeFilter**
> CreateCancerTypeFilter201Response createCancerTypeFilter(createCancerTypeFilterRequest)

Create a cancer type filter

Creates a cancer type filter. The level is derived from the parent.

### Example
```java
// Import classes:
import uk.ac.hdruk.gatewayapi.ApiClient;
import uk.ac.hdruk.gatewayapi.ApiException;
import uk.ac.hdruk.gatewayapi.Configuration;
import uk.ac.hdruk.gatewayapi.auth.*;
import uk.ac.hdruk.gatewayapi.models.*;
import uk.ac.hdruk.gatewayapi.api.CancerTypeFilterApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    CancerTypeFilterApi apiInstance = new CancerTypeFilterApi(defaultClient);
    CreateCancerTypeFilterRequest createCancerTypeFilterRequest = new CreateCancerTypeFilterRequest(); // CreateCancerTypeFilterRequest | 
    try {
      CreateCancerTypeFilter201Response result = apiInstance.createCancerTypeFilter(createCancerTypeFilterRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CancerTypeFilterApi#createCancerTypeFilter");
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
| **createCancerTypeFilterRequest** | [**CreateCancerTypeFilterRequest**](CreateCancerTypeFilterRequest.md)|  | |

### Return type

[**CreateCancerTypeFilter201Response**](CreateCancerTypeFilter201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | Invalid argument(s) |  -  |
| **401** | Unauthorized |  -  |

<a id="deleteCancerTypeFilter"></a>
# **deleteCancerTypeFilter**
> DeleteApplications200Response deleteCancerTypeFilter(filterId)

Delete a cancer type filter

Deletes the filter and all of its descendants.

### Example
```java
// Import classes:
import uk.ac.hdruk.gatewayapi.ApiClient;
import uk.ac.hdruk.gatewayapi.ApiException;
import uk.ac.hdruk.gatewayapi.Configuration;
import uk.ac.hdruk.gatewayapi.auth.*;
import uk.ac.hdruk.gatewayapi.models.*;
import uk.ac.hdruk.gatewayapi.api.CancerTypeFilterApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    CancerTypeFilterApi apiInstance = new CancerTypeFilterApi(defaultClient);
    String filterId = "0_0_2_59"; // String | 
    try {
      DeleteApplications200Response result = apiInstance.deleteCancerTypeFilter(filterId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CancerTypeFilterApi#deleteCancerTypeFilter");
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
| **filterId** | **String**|  | |

### Return type

[**DeleteApplications200Response**](DeleteApplications200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success response |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

<a id="getCancerTypeFilter"></a>
# **getCancerTypeFilter**
> GetCancerTypeFilter200Response getCancerTypeFilter(filterId)

Get a single cancer type filter

Returns a single cancer type filter with its children by filter_id

### Example
```java
// Import classes:
import uk.ac.hdruk.gatewayapi.ApiClient;
import uk.ac.hdruk.gatewayapi.ApiException;
import uk.ac.hdruk.gatewayapi.Configuration;
import uk.ac.hdruk.gatewayapi.auth.*;
import uk.ac.hdruk.gatewayapi.models.*;
import uk.ac.hdruk.gatewayapi.api.CancerTypeFilterApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    CancerTypeFilterApi apiInstance = new CancerTypeFilterApi(defaultClient);
    String filterId = "0_0_2_59"; // String | Filter ID (e.g., 0_0, 0_0_2_59)
    try {
      GetCancerTypeFilter200Response result = apiInstance.getCancerTypeFilter(filterId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CancerTypeFilterApi#getCancerTypeFilter");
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
| **filterId** | **String**| Filter ID (e.g., 0_0, 0_0_2_59) | |

### Return type

[**GetCancerTypeFilter200Response**](GetCancerTypeFilter200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success response |  -  |
| **404** | Not found |  -  |

<a id="getCancerTypeFilters"></a>
# **getCancerTypeFilters**
> GetCancerTypeFilters200Response getCancerTypeFilters(parentId, level)

Get all cancer type filters

Returns a hierarchical tree of cancer type filters

### Example
```java
// Import classes:
import uk.ac.hdruk.gatewayapi.ApiClient;
import uk.ac.hdruk.gatewayapi.ApiException;
import uk.ac.hdruk.gatewayapi.Configuration;
import uk.ac.hdruk.gatewayapi.auth.*;
import uk.ac.hdruk.gatewayapi.models.*;
import uk.ac.hdruk.gatewayapi.api.CancerTypeFilterApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    CancerTypeFilterApi apiInstance = new CancerTypeFilterApi(defaultClient);
    Integer parentId = 56; // Integer | Filter by parent ID
    Integer level = 56; // Integer | Filter by hierarchy level
    try {
      GetCancerTypeFilters200Response result = apiInstance.getCancerTypeFilters(parentId, level);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CancerTypeFilterApi#getCancerTypeFilters");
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
| **parentId** | **Integer**| Filter by parent ID | [optional] |
| **level** | **Integer**| Filter by hierarchy level | [optional] |

### Return type

[**GetCancerTypeFilters200Response**](GetCancerTypeFilters200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success response |  -  |

<a id="updateCancerTypeFilter"></a>
# **updateCancerTypeFilter**
> CreateCancerTypeFilter201Response updateCancerTypeFilter(filterId, updateCancerTypeFilterRequest)

Replace a cancer type filter

Replaces all editable fields. Changing parent_id re-derives the level of the filter and its descendants.

### Example
```java
// Import classes:
import uk.ac.hdruk.gatewayapi.ApiClient;
import uk.ac.hdruk.gatewayapi.ApiException;
import uk.ac.hdruk.gatewayapi.Configuration;
import uk.ac.hdruk.gatewayapi.auth.*;
import uk.ac.hdruk.gatewayapi.models.*;
import uk.ac.hdruk.gatewayapi.api.CancerTypeFilterApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    CancerTypeFilterApi apiInstance = new CancerTypeFilterApi(defaultClient);
    String filterId = "0_0_2_59"; // String | 
    UpdateCancerTypeFilterRequest updateCancerTypeFilterRequest = new UpdateCancerTypeFilterRequest(); // UpdateCancerTypeFilterRequest | 
    try {
      CreateCancerTypeFilter201Response result = apiInstance.updateCancerTypeFilter(filterId, updateCancerTypeFilterRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CancerTypeFilterApi#updateCancerTypeFilter");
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
| **filterId** | **String**|  | |
| **updateCancerTypeFilterRequest** | [**UpdateCancerTypeFilterRequest**](UpdateCancerTypeFilterRequest.md)|  | |

### Return type

[**CreateCancerTypeFilter201Response**](CreateCancerTypeFilter201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success response |  -  |
| **400** | Invalid argument(s) or parent cycle |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

