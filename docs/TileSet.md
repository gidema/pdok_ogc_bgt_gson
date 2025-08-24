

# TileSet

A resource describing a tileset based on the OGC TileSet Metadata Standard. At least one of the 'TileMatrixSet',  or a link with 'rel' http://www.opengis.net/def/rel/ogc/1.0/tiling-scheme

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessConstraints** | [**AccessConstraintsEnum**](#AccessConstraintsEnum) | Restrictions on the availability of the Tile Set that the user needs to be aware of before using or redistributing the Tile Set |  [optional] |
|**attribution** | **String** | Short reference to recognize the author or provider |  [optional] |
|**boundingBox** | [**Model2DBoundingBox**](Model2DBoundingBox.md) | Minimum bounding rectangle surrounding the tile matrix set, in the supported CRS |  [optional] |
|**centerPoint** | [**TileSetCenterPoint**](TileSetCenterPoint.md) |  |  [optional] |
|**created** | **OffsetDateTime** | When the Tile Set was first produced |  [optional] |
|**crs** | [**Crs**](Crs.md) | Coordinate Reference System (CRS) |  |
|**dataType** | [**DataType**](DataType.md) | Type of data represented in the tileset |  |
|**description** | **String** | Brief narrative description of this tile set |  [optional] |
|**epoch** | **BigDecimal** | Epoch of the Coordinate Reference System (CRS) |  [optional] |
|**keywords** | **List&lt;String&gt;** | keywords about this tileset |  [optional] |
|**layers** | [**List&lt;TileSetLayersInner&gt;**](TileSetLayersInner.md) |  |  [optional] |
|**license** | **String** | License applicable to the tiles |  [optional] |
|**links** | [**List&lt;Link&gt;**](Link.md) | Links to related resources. Possible link &#39;rel&#39; values are: &#39;http://www.opengis.net/def/rel/ogc/1.0/dataset&#39; for a URL pointing to the dataset, &#39;item&#39; for a URL template to get a tile; &#39;alternate&#39; for a URL pointing to another representation of the TileSetMetadata (e.g a TileJSON file); &#39;http://www.opengis.net/def/rel/ogc/1.0/tiling-scheme&#39; for a definition of the TileMatrixSet; &#39;http://www.opengis.net/def/rel/ogc/1.0/geodata&#39; for pointing to a single collection (if the tileset represents a single collection) |  |
|**mediaTypes** | **List&lt;String&gt;** | Media types available for the tiles |  [optional] |
|**pointOfContact** | **String** | Useful information to contact the authors or custodians for the Tile Set |  [optional] |
|**style** | [**TileSetStyle**](TileSetStyle.md) |  |  [optional] |
|**tileMatrixSetLimits** | [**List&lt;TileMatrixLimits&gt;**](TileMatrixLimits.md) | Limits for the TileRow and TileCol values for each TileMatrix in the tileMatrixSet. If missing, there are no limits other that the ones imposed by the TileMatrixSet. If present the TileMatrices listed are limited and the rest not available at all |  [optional] |
|**tileMatrixSetURI** | **URI** | Reference to a Tile Matrix Set on an offical source for Tile Matrix Sets such as the OGC NA definition server (http://www.opengis.net/def/tms/). Required if the tile matrix set is registered on an open official source. |  [optional] |
|**title** | **String** | A title for this tileset |  [optional] |
|**updated** | **OffsetDateTime** | Last Tile Set change/revision |  [optional] |
|**version** | **String** | Version of the Tile Set. Changes if the data behind the tiles has been changed |  [optional] |



## Enum: AccessConstraintsEnum

| Name | Value |
|---- | -----|
| UNCLASSIFIED | &quot;unclassified&quot; |
| RESTRICTED | &quot;restricted&quot; |
| CONFIDENTIAL | &quot;confidential&quot; |
| SECRET | &quot;secret&quot; |
| TOP_SECRET | &quot;topSecret&quot; |



