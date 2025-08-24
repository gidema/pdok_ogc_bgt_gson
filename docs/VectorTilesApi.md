# VectorTilesApi

All URIs are relative to *http://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**tilesDatasetVectorGetTile**](VectorTilesApi.md#tilesDatasetVectorGetTile) | **GET** /tiles/{tileMatrixSetId}/{tileMatrix}/{tileRow}/{tileCol} | Retrieve a vector tile from a collection |
| [**tilesDatasetVectorGetTileSet**](VectorTilesApi.md#tilesDatasetVectorGetTileSet) | **GET** /tiles/{tileMatrixSetId} | Retrieve the vector tileset metadata for the specified collection and tiling scheme (tile matrix set) |
| [**tilesDatasetVectorGetTileSetsList**](VectorTilesApi.md#tilesDatasetVectorGetTileSetsList) | **GET** /tiles | Retrieve a list of available vector tilesets for the specified collection |


<a id="tilesDatasetVectorGetTile"></a>
# **tilesDatasetVectorGetTile**
> File tilesDatasetVectorGetTile(tileMatrix, tileRow, tileCol, tileMatrixSetId, f)

Retrieve a vector tile from a collection

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.VectorTilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    VectorTilesApi apiInstance = new VectorTilesApi(defaultClient);
    String tileMatrix = "5"; // String | Identifier selecting one of the scales defined in the TileMatrixSet and representing the scaleDenominator the tile. For example, Ireland is fully within the Tile at WebMercatorQuad tileMatrix=5, tileRow=10 and tileCol=15.
    Integer tileRow = 10; // Integer | Row index of the tile on the selected TileMatrix. It cannot exceed the MatrixWidth-1 for the selected TileMatrix. For example, Ireland is fully within the Tile at WebMercatorQuad tileMatrix=5, tileRow=10 and tileCol=15.
    Integer tileCol = 15; // Integer | Column index of the tile on the selected TileMatrix. It cannot exceed the MatrixHeight-1 for the selected TileMatrix. For example, Ireland is fully within the Tile at WebMercatorQuad tileMatrix=5, tileRow=10 and tileCol=15.
    TileMatrixSets tileMatrixSetId = TileMatrixSets.fromValue("NetherlandsRDNewQuad"); // TileMatrixSets | Identifier for a supported TileMatrixSet
    String f = "mvt"; // String | The format of the vector tile response (e.g. json). Accepted value is 'mvt' (Mapbox Vector Tiles)
    try {
      File result = apiInstance.tilesDatasetVectorGetTile(tileMatrix, tileRow, tileCol, tileMatrixSetId, f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling VectorTilesApi#tilesDatasetVectorGetTile");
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
| **tileMatrix** | **String**| Identifier selecting one of the scales defined in the TileMatrixSet and representing the scaleDenominator the tile. For example, Ireland is fully within the Tile at WebMercatorQuad tileMatrix&#x3D;5, tileRow&#x3D;10 and tileCol&#x3D;15. | |
| **tileRow** | **Integer**| Row index of the tile on the selected TileMatrix. It cannot exceed the MatrixWidth-1 for the selected TileMatrix. For example, Ireland is fully within the Tile at WebMercatorQuad tileMatrix&#x3D;5, tileRow&#x3D;10 and tileCol&#x3D;15. | |
| **tileCol** | **Integer**| Column index of the tile on the selected TileMatrix. It cannot exceed the MatrixHeight-1 for the selected TileMatrix. For example, Ireland is fully within the Tile at WebMercatorQuad tileMatrix&#x3D;5, tileRow&#x3D;10 and tileCol&#x3D;15. | |
| **tileMatrixSetId** | [**TileMatrixSets**](.md)| Identifier for a supported TileMatrixSet | [enum: NetherlandsRDNewQuad, EuropeanETRS89_LAEAQuad, WebMercatorQuad] |
| **f** | **String**| The format of the vector tile response (e.g. json). Accepted value is &#39;mvt&#39; (Mapbox Vector Tiles) | [optional] [enum: mvt] |

### Return type

[**File**](File.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/vnd.mapbox-vector-tile, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A vector tile returned as a response. |  -  |
| **204** | No data available for this tile. |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="tilesDatasetVectorGetTileSet"></a>
# **tilesDatasetVectorGetTileSet**
> TileSet tilesDatasetVectorGetTileSet(tileMatrixSetId, f)

Retrieve the vector tileset metadata for the specified collection and tiling scheme (tile matrix set)

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.VectorTilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    VectorTilesApi apiInstance = new VectorTilesApi(defaultClient);
    TileMatrixSets tileMatrixSetId = TileMatrixSets.fromValue("NetherlandsRDNewQuad"); // TileMatrixSets | Identifier for a supported TileMatrixSet
    String f = "json"; // String | The format of the response. If no value is provided, the accept header is used to determine the format. Accepted values are 'json' or 'html'.
    try {
      TileSet result = apiInstance.tilesDatasetVectorGetTileSet(tileMatrixSetId, f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling VectorTilesApi#tilesDatasetVectorGetTileSet");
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

[**TileSet**](TileSet.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/vnd.mapbox.tile+json, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Description of the tileset |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

<a id="tilesDatasetVectorGetTileSetsList"></a>
# **tilesDatasetVectorGetTileSetsList**
> InlineObject tilesDatasetVectorGetTileSetsList(f)

Retrieve a list of available vector tilesets for the specified collection

### Example
```java
// Import classes:
import nl.pdok.ogc.bgt.ApiClient;
import nl.pdok.ogc.bgt.ApiException;
import nl.pdok.ogc.bgt.Configuration;
import nl.pdok.ogc.bgt.models.*;
import nl.pdok.ogc.bgt.api.VectorTilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost:8080");

    VectorTilesApi apiInstance = new VectorTilesApi(defaultClient);
    String f = "json"; // String | The format of the response. If no value is provided, the accept header is used to determine the format. Accepted values are 'json' or 'html'.
    try {
      InlineObject result = apiInstance.tilesDatasetVectorGetTileSetsList(f);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling VectorTilesApi#tilesDatasetVectorGetTileSetsList");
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

[**InlineObject**](InlineObject.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/html, application/problem+json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of available tilesets. |  -  |
| **400** | Bad request: For example, invalid or unknown query parameters. |  -  |
| **404** | Not found: The requested resource does not exist on the server. For example, a path parameter had an incorrect value. |  -  |
| **406** | Not acceptable: The requested media type is not supported by this resource. |  -  |
| **500** | Internal server error: An unexpected server error occurred. |  -  |
| **502** | Bad Gateway: An unexpected error occurred while forwarding/proxying the request to another server. |  -  |

