

# TileMatrixSetTileMatricesInner

A tile matrix, usually corresponding to a particular zoom level of a TileMatrixSet.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**cellSize** | **BigDecimal** | Cell size of this tile matrix |  |
|**cornerOfOrigin** | [**CornerOfOriginEnum**](#CornerOfOriginEnum) | The corner of the tile matrix (_topLeft_ or _bottomLeft_) used as the origin for numbering tile rows and columns. This corner is also a corner of the (0, 0) tile. |  [optional] |
|**description** | **String** | Brief narrative description of this tile matrix set, normally available for display to a human |  [optional] |
|**id** | **String** | Identifier selecting one of the scales defined in the TileMatrixSet and representing the scaleDenominator the tile. Implementation of &#39;identifier&#39; |  |
|**keywords** | **List&lt;String&gt;** | Unordered list of one or more commonly used or formalized word(s) or phrase(s) used to describe this dataset |  [optional] |
|**matrixHeight** | **BigDecimal** | Width of the matrix (number of tiles in width) |  |
|**matrixWidth** | **BigDecimal** | Height of the matrix (number of tiles in height) |  |
|**pointOfOrigin** | **List&lt;BigDecimal&gt;** | Precise position in CRS coordinates of the corner of origin (e.g. the top-left corner) for this tile matrix. This position is also a corner of the (0, 0) tile. In previous version, this was &#39;topLeftCorner&#39; and &#39;cornerOfOrigin&#39; did not exist. |  |
|**scaleDenominator** | **BigDecimal** | Scale denominator of this tile matrix |  |
|**tileHeight** | **BigDecimal** | Height of each tile of this tile matrix in pixels |  |
|**tileWidth** | **BigDecimal** | Width of each tile of this tile matrix in pixels |  |
|**title** | **String** | Title of this tile matrix, normally used for display to a human |  [optional] |
|**variableMatrixWidths** | [**List&lt;TileMatrixSetTileMatricesInnerVariableMatrixWidthsInner&gt;**](TileMatrixSetTileMatricesInnerVariableMatrixWidthsInner.md) | Describes the rows that has variable matrix width |  [optional] |



## Enum: CornerOfOriginEnum

| Name | Value |
|---- | -----|
| TOP_LEFT | &quot;topLeft&quot; |
| BOTTOM_LEFT | &quot;bottomLeft&quot; |



