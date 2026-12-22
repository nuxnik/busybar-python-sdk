# AppRunningResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_id** | **str** | JavaScript application id | 

## Example

```python
from busybar_python_sdk.models.app_running_result import AppRunningResult

# TODO update the JSON string below
json = "{}"
# create an instance of AppRunningResult from a JSON string
app_running_result_instance = AppRunningResult.from_json(json)
# print the JSON string representation of the object
print(AppRunningResult.to_json())

# convert the object into a dict
app_running_result_dict = app_running_result_instance.to_dict()
# create an instance of AppRunningResult from a dict
app_running_result_from_dict = AppRunningResult.from_dict(app_running_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


