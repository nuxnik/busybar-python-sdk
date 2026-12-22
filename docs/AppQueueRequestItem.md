# AppQueueRequestItem

Single item to be sent as an app operation queue command

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_id** | **str** | JavaScript application id | 
**operation** | [**AppQueueRequestOperation**](AppQueueRequestOperation.md) |  | 

## Example

```python
from busybar_python_sdk.models.app_queue_request_item import AppQueueRequestItem

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueRequestItem from a JSON string
app_queue_request_item_instance = AppQueueRequestItem.from_json(json)
# print the JSON string representation of the object
print(AppQueueRequestItem.to_json())

# convert the object into a dict
app_queue_request_item_dict = app_queue_request_item_instance.to_dict()
# create an instance of AppQueueRequestItem from a dict
app_queue_request_item_from_dict = AppQueueRequestItem.from_dict(app_queue_request_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


