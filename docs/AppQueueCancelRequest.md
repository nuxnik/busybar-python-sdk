# AppQueueCancelRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_id** | **int** | Numeric identifier of the item in the queue. Starts at 0 for the first queue operation after reset and wraps back to 0 on overflow.  | 

## Example

```python
from busybar_python_sdk.models.app_queue_cancel_request import AppQueueCancelRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AppQueueCancelRequest from a JSON string
app_queue_cancel_request_instance = AppQueueCancelRequest.from_json(json)
# print the JSON string representation of the object
print(AppQueueCancelRequest.to_json())

# convert the object into a dict
app_queue_cancel_request_dict = app_queue_cancel_request_instance.to_dict()
# create an instance of AppQueueCancelRequest from a dict
app_queue_cancel_request_from_dict = AppQueueCancelRequest.from_dict(app_queue_cancel_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


