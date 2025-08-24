

# TileSetLayersInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**attribution** | **String** | Short reference to recognize the author or provider |  [optional] |
|**boundingBox** | [**Model2DBoundingBox**](Model2DBoundingBox.md) | Minimum bounding rectangle surrounding the layer |  [optional] |
|**created** | **OffsetDateTime** | When the layer was first produced |  [optional] |
|**crs** | [**Crs**](Crs.md) | Coordinate Reference System (CRS) |  [optional] |
|**dataType** | [**DataType**](DataType.md) | Type of data represented in the layer |  |
|**description** | **String** | Brief narrative description of this tile matrix set, normally available for display to a human |  [optional] |
|**epoch** | **BigDecimal** | Epoch of the Coordinate Reference System (CRS) |  [optional] |
|**featureType** | **String** | Feature type identifier. Only applicable to layers of datatype &#39;geometries&#39; |  [optional] |
|**geoDataClasses** | **List&lt;String&gt;** | URI identifying a class of data contained in this layer (useful to determine compatibility with styles or processes) |  [optional] |
|**geometryDimension** | **Integer** | The geometry dimension of the features shown in this layer (0: points, 1: curves, 2: surfaces, 3: solids), unspecified: mixed or unknown |  [optional] |
|**id** | **String** | Unique identifier of the Layer. Implementation of &#39;identifier&#39; |  |
|**keywords** | **String** | Unordered list of one or more commonly used or formalized word(s) or phrase(s) used to describe this layer |  [optional] |
|**license** | **String** | License applicable to the tiles |  [optional] |
|**links** | [**List&lt;Link&gt;**](Link.md) | Links related to this layer. Possible link &#39;rel&#39; values are: &#39;geodata&#39; for a URL pointing to the collection of geospatial data. |  [optional] |
|**maxCellSize** | **BigDecimal** | Maximum cell size for usage of the layer |  [optional] |
|**maxScaleDenominator** | **BigDecimal** | Maximum scale denominator for usage of the layer |  [optional] |
|**maxTileMatrix** | **String** | TileMatrix identifier associated with the minScaleDenominator |  [optional] |
|**minCellSize** | **BigDecimal** | Minimum cell size for usage of the layer |  [optional] |
|**minScaleDenominator** | **BigDecimal** | Minimum scale denominator for usage of the layer |  [optional] |
|**minTileMatrix** | **String** | TileMatrix identifier associated with the maxScaleDenominator |  [optional] |
|**pointOfContact** | **String** | Useful information to contact the authors or custodians for the layer (e.g. e-mail address, a physical address,  phone numbers, etc) |  [optional] |
|**propertiesSchema** | [**TileSetLayersInnerPropertiesSchema**](TileSetLayersInnerPropertiesSchema.md) |  |  [optional] |
|**publisher** | **String** | Organization or individual responsible for making the layer available |  [optional] |
|**style** | [**Model1**](Model1.md) | Style used to generate the layer in the tileset |  [optional] |
|**theme** | **String** | Category where the layer can be grouped |  [optional] |
|**title** | **String** | Title of this tile matrix set, normally used for display to a human |  [optional] |
|**updated** | **OffsetDateTime** | Last layer change/revision |  [optional] |



