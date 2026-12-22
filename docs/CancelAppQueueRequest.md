# CancelAppQueueRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_id** | **int** | Numeric identifier of the item in the queue. Starts at 0 for the first queue operation after reset and wraps back to 0 on overflow.  | 
**all** | **bool** |  | 

## Example

```python
from busybar_python_sdk.models.cancel_app_queue_request import CancelAppQueueRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CancelAppQueueRequest from a JSON string
cancel_app_queue_request_instance = CancelAppQueueRequest.from_json(json)
# print the JSON string representation of the object
print(CancelAppQueueRequest.to_json())

# convert the object into a dict
cancel_app_queue_request_dict = cancel_app_queue_request_instance.to_dict()
# create an instance of CancelAppQueueRequest from a dict
cancel_app_queue_request_from_dict = CancelAppQueueRequest.from_dict(cancel_app_queue_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


