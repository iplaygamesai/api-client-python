# ListWidgetTokens200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**List[ListWidgetTokens200ResponseDataInner]**](ListWidgetTokens200ResponseDataInner.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.list_widget_tokens200_response import ListWidgetTokens200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListWidgetTokens200Response from a JSON string
list_widget_tokens200_response_instance = ListWidgetTokens200Response.from_json(json)
# print the JSON string representation of the object
print(ListWidgetTokens200Response.to_json())

# convert the object into a dict
list_widget_tokens200_response_dict = list_widget_tokens200_response_instance.to_dict()
# create an instance of ListWidgetTokens200Response from a dict
list_widget_tokens200_response_from_dict = ListWidgetTokens200Response.from_dict(list_widget_tokens200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


