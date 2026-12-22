# AppQueueAddResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**List[AppQueueResponseItem]**](AppQueueResponseItem.md) |  | 

## Example

```python
from busybar_python_sdk.models.app_queue_add_response import AppQueueAddResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueAddResponse from a JSON string
app_queue_add_response_instance = AppQueueAddResponse.from_json(json)
# print the JSON string representation of the object
print(AppQueueAddResponse.to_json())

# convert the object into a dict
app_queue_add_response_dict = app_queue_add_response_instance.to_dict()
# create an instance of AppQueueAddResponse from a dict
app_queue_add_response_from_dict = AppQueueAddResponse.from_dict(app_queue_add_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


