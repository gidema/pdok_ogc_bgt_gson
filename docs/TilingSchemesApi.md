# TilingSchemesApi

All URIs are relative to *http://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**tileMatrixSetsDatasetVectorGetTileSet**](TilingSchemesApi.md#tileMatrixSetsDatasetVectorGetTileSet) | **GET** /tileMatrixSets/{tileMatrixSetId} | Retrieve the definition of the specified tiling scheme (tile matrix set) |
| [**tileMatrixSetsDatasetVectorGetTileSetsList**](TilingSchemesApi.md#tileMatrixSetsDatasetVectorGetTileSetsList) | **GET** /tileMatrixSets | Retrieve the list of available tiling schemes (tile matrix sets) |


<a id="tileMatrixSetsDatasetVectorGetTileSet"></a>
# **tileMatrixSetsDatasetVectorGetTileSet**
> TileMatrixSet tileMatrixSetsDatasetVectorGetTileSet(tileMatrixSetId, f)

Retrieve the definition of the specified tiling scheme (tile matrix set)

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.TilingSchemesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    TilingSchemesApi apiInstance = new TilingSchemesApi(defaultClient);
    TileMatrixSets tileMatrixSetId = TileMatrixSets.fromValue("NetherlandsRDNewQuad"); // TileMatrixSets | Identifier for a supported TileMatrixSet
    String f = "json"; // String | The format of the response. If no value is provided, the accept header is used to determine the format. Accepted values are 'json' or 'html'.
    try {
      TileMatrixSet result = apiInstance.tileMatrixSetsDatasetVectorGetTileSet(tileMatrixSetId, f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling TilingSchemesApi#tileMatrixSetsDatasetVectorGetTileSet");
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
| **tileMatrixSetId** | [**TileMatrixSets**](.md)| Identifier for a supported TileMatrixSet | [enum: NetherlandsRDNewQuad, EuropeanETRS89_LAEAQuad, WebMercatorQuad] |
| **f** | **String**| The format of the response. If no value is provided, the accept header is used to determine the format. Accepted values are &#39;json&#39; or &#39;html&#39;. | [optional] [enum: json, html] |

### Return type

[**TileMatrixSet**](TileMatrixSet.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | tile matrix set |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="tileMatrixSetsDatasetVectorGetTileSetsList"></a>
# **tileMatrixSetsDatasetVectorGetTileSetsList**
> InlineObject1 tileMatrixSetsDatasetVectorGetTileSetsList(f)

Retrieve the list of available tiling schemes (tile matrix sets)

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.TilingSchemesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    TilingSchemesApi apiInstance = new TilingSchemesApi(defaultClient);
    String f = "json"; // String | The format of the response. If no value is provided, the accept header is used to determine the format. Accepted values are 'json' or 'html'.
    try {
      InlineObject1 result = apiInstance.tileMatrixSetsDatasetVectorGetTileSetsList(f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling TilingSchemesApi#tileMatrixSetsDatasetVectorGetTileSetsList");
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
| **f** | **String**| The format of the response. If no value is provided, the accept header is used to determine the format. Accepted values are &#39;json&#39; or &#39;html&#39;. | [optional] [enum: json, html] |

### Return type

[**InlineObject1**](InlineObject1.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of tile matrix sets (tiling schemes). |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

