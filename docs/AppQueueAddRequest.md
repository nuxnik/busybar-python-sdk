# AppQueueAddRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operations** | [**List[AppQueueRequestItem]**](AppQueueRequestItem.md) |  | 

## Example

```python
from busybar_python_sdk.models.app_queue_add_request import AppQueueAddRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueAddRequest from a JSON string
app_queue_add_request_instance = AppQueueAddRequest.from_json(json)
# print the JSON string representation of the object
print(AppQueueAddRequest.to_json())

# convert the object into a dict
app_queue_add_request_dict = app_queue_add_request_instance.to_dict()
# create an instance of AppQueueAddRequest from a dict
app_queue_add_request_from_dict = AppQueueAddRequest.from_dict(app_queue_add_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


