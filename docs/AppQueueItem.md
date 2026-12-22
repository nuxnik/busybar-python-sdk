# AppQueueItem

Single item of the app operation queue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_id** | **int** | Numeric identifier of the item in the queue. Starts at 0 for the first queue operation after reset and wraps back to 0 on overflow.  | 
**app_id** | **str** | JavaScript application id | 
**operation** | [**AppQueueOperation**](AppQueueOperation.md) |  | 
**status** | [**AppQueueStatus**](AppQueueStatus.md) |  | 
**detail** | [**AppQueueDetail**](AppQueueDetail.md) |  | [optional] 

## Example

```python
from busybar_python_sdk.models.app_queue_item import AppQueueItem

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueItem from a JSON string
app_queue_item_instance = AppQueueItem.from_json(json)
# print the JSON string representation of the object
print(AppQueueItem.to_json())

# convert the object into a dict
app_queue_item_dict = app_queue_item_instance.to_dict()
# create an instance of AppQueueItem from a dict
app_queue_item_from_dict = AppQueueItem.from_dict(app_queue_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


