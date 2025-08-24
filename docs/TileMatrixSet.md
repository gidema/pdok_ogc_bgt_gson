

# TileMatrixSet

A definition of a tile matrix set following the Tile Matrix Set standard. For tileset metadata, such a description (in `tileMatrixSet` property) is only required for offline use, as an alternative to a link with a `http://www.opengis.net/def/rel/ogc/1.0/tiling-scheme` relation type.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**boundingBox** | [**Model2DBoundingBox**](Model2DBoundingBox.md) | Minimum bounding rectangle surrounding the tile matrix set, in the supported CRS |  [optional] |
|**crs** | [**Crs**](Crs.md) | Coordinate Reference System (CRS) |  |
|**description** | **String** | Brief narrative description of this tile matrix set, normally available for display to a human |  [optional] |
|**id** | **String** | Tile matrix set identifier. Implementation of &#39;identifier&#39; |  [optional] |
|**keywords** | **List&lt;String&gt;** | Unordered list of one or more commonly used or formalized word(s) or phrase(s) used to describe this tile matrix set |  [optional] |
|**orderedAxes** | **List&lt;String&gt;** |  |  [optional] |
|**tileMatrices** | [**List&lt;TileMatrixSetTileMatricesInner&gt;**](TileMatrixSetTileMatricesInner.md) | Describes scale levels and its tile matrices |  |
|**title** | **String** | Title of this tile matrix set, normally used for display to a human |  [optional] |
|**uri** | **URI** | Reference to an official source for this tileMatrixSet |  [optional] |
|**wellKnownScaleSet** | **URI** | Reference to a well-known scale set |  [optional] |



