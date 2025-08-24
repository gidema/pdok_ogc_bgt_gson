

# StyleMetadata


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessConstraints** | [**AccessConstraintsEnum**](#AccessConstraintsEnum) |  |  [optional] |
|**dates** | [**Dates**](Dates.md) |  |  [optional] |
|**description** | **String** |  |  [optional] |
|**id** | **String** |  |  |
|**keywords** | **List&lt;String&gt;** |  |  [optional] |
|**layers** | [**List&lt;StyleLayer&gt;**](StyleLayer.md) |  |  [optional] |
|**links** | [**List&lt;Link&gt;**](Link.md) | The links may reference related resources. It is recommended to include a link to a thumbnail with link relation &#x60;preview&#x60; (specified by RFC 6903) and the appropriate media type in the &#x60;type&#x60; parameter. The thumbnail may be an image that is published as a resource in the API, it may reference an appropriate raster tile, a map request, etc. |  [optional] |
|**pointOfContact** | **String** |  |  [optional] |
|**scope** | [**ScopeEnum**](#ScopeEnum) |  |  [optional] |
|**stylesheets** | [**List&lt;Stylesheet&gt;**](Stylesheet.md) |  |  [optional] |
|**title** | **String** |  |  [optional] |
|**version** | **String** |  |  [optional] |



## Enum: AccessConstraintsEnum

| Name | Value |
|---- | -----|
| UNCLASSIFIED | &quot;unclassified&quot; |
| CONFIDENTIAL | &quot;confidential&quot; |
| RESTRICTED | &quot;restricted&quot; |
| SECRET | &quot;secret&quot; |
| TOP_SECRET | &quot;topSecret&quot; |



## Enum: ScopeEnum

| Name | Value |
|---- | -----|
| STYLE | &quot;style&quot; |



