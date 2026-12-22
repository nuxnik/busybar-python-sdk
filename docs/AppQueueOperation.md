# AppQueueOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**AppQueueOperationType**](AppQueueOperationType.md) |  | 
**version** | **str** | Version in SemVer (x.y.z) format | [optional] 

## Example

```python
from busybar_python_sdk.models.app_queue_operation import AppQueueOperation

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueOperation from a JSON string
app_queue_operation_instance = AppQueueOperation.from_json(json)
# print the JSON string representation of the object
print(AppQueueOperation.to_json())

# convert the object into a dict
app_queue_operation_dict = app_queue_operation_instance.to_dict()
# create an instance of AppQueueOperation from a dict
app_queue_operation_from_dict = AppQueueOperation.from_dict(app_queue_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


