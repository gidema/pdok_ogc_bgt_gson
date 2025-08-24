

# TemporalExtent

The temporal extent of the element in the collection.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**interval** | **List&lt;List&lt;OffsetDateTime&gt;&gt;** | One or more time intervals that describe the temporal extent of the dataset. The value &#x60;null&#x60; is supported and indicates an open time intervall. In the Core only a single time interval is supported. Extensions may support multiple intervals. If multiple intervals are provided, the union of the intervals describes the temporal extent. |  [optional] |
|**trs** | **Trs** |  |  [optional] |



