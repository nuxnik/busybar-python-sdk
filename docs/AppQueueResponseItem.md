# AppQueueResponseItem

Single item of the app operation queue response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_id** | **str** | JavaScript application id | [optional] 
**operation** | [**AppQueueOperation**](AppQueueOperation.md) |  | [optional] 
**item_id** | **int** | Numeric identifier of the item in the queue. Starts at 0 for the first queue operation after reset and wraps back to 0 on overflow.  | [optional] 
**error** | [**AppQueueError**](AppQueueError.md) |  | [optional] 

## Example

```python
from busybar_python_sdk.models.app_queue_response_item import AppQueueResponseItem

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueResponseItem from a JSON string
app_queue_response_item_instance = AppQueueResponseItem.from_json(json)
# print the JSON string representation of the object
print(AppQueueResponseItem.to_json())

# convert the object into a dict
app_queue_response_item_dict = app_queue_response_item_instance.to_dict()
# create an instance of AppQueueResponseItem from a dict
app_queue_response_item_from_dict = AppQueueResponseItem.from_dict(app_queue_response_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


