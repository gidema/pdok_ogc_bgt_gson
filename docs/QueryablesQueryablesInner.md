

# QueryablesQueryablesInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**description** | **String** | a description of the property |  [optional] |
|**id** | **String** | the property name for use in expressions |  |
|**mediaTypes** | **List&lt;String&gt;** | In cases where a property is available only in a subset of the supported feature encodings, the list of the media types of the encodings can be specified.  This capabilitiy is also needed for cases where the names of properties may differ between feature encodings. For example,  identifiers in an XML/GML encoding may include a namespace,  in GeoJSON or MVT this is not the case.   There are other reasons, too. For example, the property identifier in a Shapefile may be different because of length restrictions. |  [optional] |
|**required** | **Boolean** | indicator whether the property is always present in features |  [optional] |
|**title** | **String** | the title of the property for presentation to a human user |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) | the data type of the property |  |
|**values** | **List&lt;String&gt;** | the list of values of the property |  |
|**range** | **List&lt;OffsetDateTime&gt;** | a range of valid values; open range can be expressed using &#x60;null&#x60; |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| STRING | &quot;string&quot; |
| URI | &quot;uri&quot; |
| ENUM | &quot;enum&quot; |
| NUMBER | &quot;number&quot; |
| INTEGER | &quot;integer&quot; |
| DATE | &quot;date&quot; |
| DATE_TIME | &quot;dateTime&quot; |
| BOOLEAN | &quot;boolean&quot; |



