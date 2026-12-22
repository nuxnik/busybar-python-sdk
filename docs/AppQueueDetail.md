# AppQueueDetail

Additional status of the ongoing operation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**step** | **str** |  | 
**progress** | **int** |  | [optional] 

## Example

```python
from busybar_python_sdk.models.app_queue_detail import AppQueueDetail

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueDetail from a JSON string
app_queue_detail_instance = AppQueueDetail.from_json(json)
# print the JSON string representation of the object
print(AppQueueDetail.to_json())

# convert the object into a dict
app_queue_detail_dict = app_queue_detail_instance.to_dict()
# create an instance of AppQueueDetail from a dict
app_queue_detail_from_dict = AppQueueDetail.from_dict(app_queue_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


