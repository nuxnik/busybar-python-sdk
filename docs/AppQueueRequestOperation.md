# AppQueueRequestOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**AppQueueOperationType**](AppQueueOperationType.md) |  | 

## Example

```python
from busybar_python_sdk.models.app_queue_request_operation import AppQueueRequestOperation

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueRequestOperation from a JSON string
app_queue_request_operation_instance = AppQueueRequestOperation.from_json(json)
# print the JSON string representation of the object
print(AppQueueRequestOperation.to_json())

# convert the object into a dict
app_queue_request_operation_dict = app_queue_request_operation_instance.to_dict()
# create an instance of AppQueueRequestOperation from a dict
app_queue_request_operation_from_dict = AppQueueRequestOperation.from_dict(app_queue_request_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


