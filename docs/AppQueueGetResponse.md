# AppQueueGetResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**List[AppQueueItem]**](AppQueueItem.md) |  | 

## Example

```python
from busybar_python_sdk.models.app_queue_get_response import AppQueueGetResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueGetResponse from a JSON string
app_queue_get_response_instance = AppQueueGetResponse.from_json(json)
# print the JSON string representation of the object
print(AppQueueGetResponse.to_json())

# convert the object into a dict
app_queue_get_response_dict = app_queue_get_response_instance.to_dict()
# create an instance of AppQueueGetResponse from a dict
app_queue_get_response_from_dict = AppQueueGetResponse.from_dict(app_queue_get_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


