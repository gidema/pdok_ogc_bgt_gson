

# TileSetItem

A minimal tileset element for use within a list of tilesets linking to full description of those tilesets.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**crs** | [**Crs**](Crs.md) | Coordinate Reference System (CRS) |  |
|**dataType** | [**DataType**](DataType.md) | Type of data represented in the tileset |  |
|**links** | [**List&lt;Link&gt;**](Link.md) | Links to related resources. A &#39;self&#39; link to the tileset as well as a &#39;http://www.opengis.net/def/rel/ogc/1.0/tiling-scheme&#39; link to a definition of the TileMatrixSet are required. |  |
|**tileMatrixSetURI** | **URI** | Reference to a Tile Matrix Set on an offical source for Tile Matrix Sets such as the OGC NA definition server (http://www.opengis.net/def/tms/). Required if the tile matrix set is registered on an open official source. |  [optional] |
|**title** | **String** | A title for this tileset |  [optional] |



