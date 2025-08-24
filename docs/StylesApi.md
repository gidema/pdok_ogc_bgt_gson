# StylesApi

All URIs are relative to *http://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getStyle**](StylesApi.md#getStyle) | **GET** /styles/{styleId} | fetch a style by id |
| [**getStyleLegend**](StylesApi.md#getStyleLegend) | **GET** /styles/{styleId}/legend | fetch the legend of the style |
| [**getStyleMetadata**](StylesApi.md#getStyleMetadata) | **GET** /styles/{styleId}/metadata | fetch the metadata about a style |
| [**getStyleSet**](StylesApi.md#getStyleSet) | **GET** /styles | information about the available styles |


<a id="getStyle"></a>
# **getStyle**
> getStyle(styleId, f)

fetch a style by id

Fetches the style with identifier &#x60;styleId&#x60;. The set of available styles can be retrieved at &#x60;/styles&#x60;.  Not all styles are available in all style encodings.

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.StylesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    StylesApi apiInstance = new StylesApi(defaultClient);
    String styleId = "styleId_example"; // String | Local identifier of a style. \\ A list of all available styles can be found under the /styles path.
    String f = "mapbox"; // String | (informative) \\ The content type of the response. If no value is provided, the standard http rules apply, i.e., the accept header will be used to determine the format.
    try {
      apiInstance.getStyle(styleId, f);
    } catch (ApiException e) {
      System.err.println("Exception when calling StylesApi#getStyle");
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
| **styleId** | **String**| Local identifier of a style. \\ A list of all available styles can be found under the /styles path. | |
| **f** | **String**| (informative) \\ The content type of the response. If no value is provided, the standard http rules apply, i.e., the accept header will be used to determine the format. | [optional] [enum: mapbox, sld10, sld11] |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The style |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="getStyleLegend"></a>
# **getStyleLegend**
> File getStyleLegend(styleId)

fetch the legend of the style

Fetches the legend for a style as a PNG image (when available). The legend describes the symbols, colors and texts used in the style.

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.StylesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    StylesApi apiInstance = new StylesApi(defaultClient);
    String styleId = "styleId_example"; // String | Local identifier of a style. \\ A list of all available styles can be found under the /styles path.
    try {
      File result = apiInstance.getStyleLegend(styleId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StylesApi#getStyleLegend");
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
| **styleId** | **String**| Local identifier of a style. \\ A list of all available styles can be found under the /styles path. | |

### Return type

[**File**](File.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: image/png, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The legend for the style. |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="getStyleMetadata"></a>
# **getStyleMetadata**
> StyleMetadata getStyleMetadata(styleId, f)

fetch the metadata about a style

Style metadata is essential information about a style in order to support users to discover and select styles for rendering their data and for visual style editors to create user interfaces for editing a style.  This operations returns the metadata for the requested style as a single document.  The stylesheet of the style will typically include some the metadata, too.

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.StylesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    StylesApi apiInstance = new StylesApi(defaultClient);
    String styleId = "styleId_example"; // String | Local identifier of a style. \\ A list of all available styles can be found under the /styles path.
    String f = "json"; // String | The format of the response. If no value is provided, the standard http rules apply, i.e., the accept header is used to determine the format.  The only pre-defined value is \"json\". The response to other values is determined by the server.
    try {
      StyleMetadata result = apiInstance.getStyleMetadata(styleId, f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StylesApi#getStyleMetadata");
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
| **styleId** | **String**| Local identifier of a style. \\ A list of all available styles can be found under the /styles path. | |
| **f** | **String**| The format of the response. If no value is provided, the standard http rules apply, i.e., the accept header is used to determine the format.  The only pre-defined value is \&quot;json\&quot;. The response to other values is determined by the server. | [optional] [enum: json] |

### Return type

[**StyleMetadata**](StyleMetadata.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The metadata for the style. |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="getStyleSet"></a>
# **getStyleSet**
> StyleSet getStyleSet(f)

information about the available styles

This operation fetches the set of styles available. For each style the id, a title, links to the stylesheet of the style in each supported encoding, and the link to the metadata is provided.

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.StylesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    StylesApi apiInstance = new StylesApi(defaultClient);
    String f = "json"; // String | The format of the response. If no value is provided, the standard http rules apply, i.e., the accept header is used to determine the format.  The only pre-defined value is \"json\". The response to other values is determined by the server.
    try {
      StyleSet result = apiInstance.getStyleSet(f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StylesApi#getStyleSet");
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
| **f** | **String**| The format of the response. If no value is provided, the standard http rules apply, i.e., the accept header is used to determine the format.  The only pre-defined value is \&quot;json\&quot;. The response to other values is determined by the server. | [optional] [enum: json] |

### Return type

[**StyleSet**](StyleSet.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The set of available styles |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

