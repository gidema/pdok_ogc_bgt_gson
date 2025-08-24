

# Collection


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**attribution** | **String** | The provider of the source data for the collection. |  [optional] |
|**crs** | **List&lt;String&gt;** | The list of coordinate reference systems supported by the service. The first item is the default coordinate reference system. |  |
|**description** | **String** | a description of the collection |  [optional] |
|**extent** | [**Extent**](Extent.md) |  |  [optional] |
|**id** | **String** | identifier of the collection used, for example, in URIs |  |
|**keywords** | [**List&lt;Keyword&gt;**](Keyword.md) | keywords about the elements in the collection |  [optional] |
|**links** | [**List&lt;Link&gt;**](Link.md) |  |  |
|**storageCrs** | **URI** | the CRS identifier, from the list of supported CRS identifiers, that may be used to retrieve features from a collection without the need to apply a CRS transformation |  [optional] |
|**storageCrsCoordinateEpoch** | **BigDecimal** | point in time at which coordinates in the spatial feature collection are referenced to the dynamic coordinate reference system in &#x60;storageCrs&#x60;, that may be used to retrieve features from a collection without the need to apply a change of coordinate epoch. It is expressed as a decimal year in the Gregorian calendar |  [optional] |
|**title** | **String** | human readable title of the collection |  [optional] |



