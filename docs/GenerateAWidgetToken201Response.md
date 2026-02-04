# GenerateAWidgetToken201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**GenerateAWidgetToken201ResponseData**](GenerateAWidgetToken201ResponseData.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.generate_a_widget_token201_response import GenerateAWidgetToken201Response

# TODO update the JSON string below
json = "{}"
# create an instance of GenerateAWidgetToken201Response from a JSON string
generate_a_widget_token201_response_instance = GenerateAWidgetToken201Response.from_json(json)
# print the JSON string representation of the object
print(GenerateAWidgetToken201Response.to_json())

# convert the object into a dict
generate_a_widget_token201_response_dict = generate_a_widget_token201_response_instance.to_dict()
# create an instance of GenerateAWidgetToken201Response from a dict
generate_a_widget_token201_response_from_dict = GenerateAWidgetToken201Response.from_dict(generate_a_widget_token201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


