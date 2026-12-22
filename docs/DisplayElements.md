# DisplayElements


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application_name** | **str** | Application name for organizing assets | 
**priority** | **int** | Draw priority in the range [1, 100] inclusive. When nothing is drawn through this API, a draw request is accepted if its priority is greater than or equal to (&gt;&#x3D;) the priority of the currently running system app: stub/poweroff apps &#x3D; 0, any standard built-in app &#x3D; 10. A request with the same application_name as the current drawing updates it at an equal or higher priority. A request from a different application_name replaces the current drawing only with a strictly higher (&gt;) priority; an equal priority is rejected. During a BUSY or CUSTOM session (work, rest or pause), no draw request is accepted, whatever its priority. The draw API only accepts values 1–100; 0 is reserved for internal use. | [optional] [default to 50]
**led_notification_color** | **str** | Color to blink the status LED, in #RRGGBBAA format. If not specified, the LED will not blink. | [optional] 
**elements** | [**List[DisplayElementsElementsInner]**](DisplayElementsElementsInner.md) | Array of elements to display | 

## Example

```python
from busybar_python_sdk.models.display_elements import DisplayElements

# TODO update the JSON string below
json = "{}"
# create an instance of DisplayElements from a JSON string
display_elements_instance = DisplayElements.from_json(json)
# print the JSON string representation of the object
print(DisplayElements.to_json())

# convert the object into a dict
display_elements_dict = display_elements_instance.to_dict()
# create an instance of DisplayElements from a dict
display_elements_from_dict = DisplayElements.from_dict(display_elements_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


