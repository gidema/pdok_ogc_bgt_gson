# CommonApi

All URIs are relative to *http://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getConformanceDeclaration**](CommonApi.md#getConformanceDeclaration) | **GET** /conformance | API conformance definition |
| [**getLandingPage**](CommonApi.md#getLandingPage) | **GET** / | Landing page |
| [**getOpenApi**](CommonApi.md#getOpenApi) | **GET** /api | This document |


<a id="getConformanceDeclaration"></a>
# **getConformanceDeclaration**
> ConfClasses getConformanceDeclaration(f)

API conformance definition

A list of all conformance classes specified in a standard that the server conforms to.

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.CommonApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    CommonApi apiInstance = new CommonApi(defaultClient);
    String f = "json"; // String | The optional f parameter indicates the output format that the server shall provide as part of the response document.  The default format is JSON.
    try {
      ConfClasses result = apiInstance.getConformanceDeclaration(f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CommonApi#getConformanceDeclaration");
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
| **f** | **String**| The optional f parameter indicates the output format that the server shall provide as part of the response document.  The default format is JSON. | [optional] [default to json] [enum: json, html] |

### Return type

[**ConfClasses**](ConfClasses.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The URIs of all conformance classes supported by the server.  To support \&quot;generic\&quot; clients that want to access multiple OGC API Features implementations - and not \&quot;just\&quot; a specific API / server, the server declares the conformance classes it implements and conforms to. |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="getLandingPage"></a>
# **getLandingPage**
> LandingPage getLandingPage(f)

Landing page

The landing page provides links to the API definition and the conformance statements for this API.

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.CommonApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    CommonApi apiInstance = new CommonApi(defaultClient);
    String f = "json"; // String | The optional f parameter indicates the output format that the server shall provide as part of the response document.  The default format is JSON.
    try {
      LandingPage result = apiInstance.getLandingPage(f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CommonApi#getLandingPage");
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
| **f** | **String**| The optional f parameter indicates the output format that the server shall provide as part of the response document.  The default format is JSON. | [optional] [default to json] [enum: json, html] |

### Return type

[**LandingPage**](LandingPage.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/vnd.oai.openapi+json;version=3.0, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The landing page provides links to the API definition (link relations &#x60;service-desc&#x60; and &#x60;service-doc&#x60;), and the Conformance declaration (path &#x60;/conformance&#x60;, link relation &#x60;conformance&#x60;). |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="getOpenApi"></a>
# **getOpenApi**
> getOpenApi(f)

This document

This document

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.CommonApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    CommonApi apiInstance = new CommonApi(defaultClient);
    String f = "json"; // String | The optional f parameter indicates the output format that the server shall provide as part of the response document.  The default format is JSON.
    try {
      apiInstance.getOpenApi(f);
    } catch (ApiException e) {
      System.err.println("Exception when calling CommonApi#getOpenApi");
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
| **f** | **String**| The optional f parameter indicates the output format that the server shall provide as part of the response document.  The default format is JSON. | [optional] [default to json] [enum: json, html] |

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
| **200** | General Success response. |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

