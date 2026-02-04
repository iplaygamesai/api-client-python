# GenerateAWidgetToken201ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**token** | **str** |  | [optional] 
**widget_type** | **str** |  | [optional] 
**player_id** | **str** |  | [optional] 
**allowed_pool_types** | **List[str]** |  | [optional] 
**expires_at** | **str** |  | [optional] 
**created_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.generate_a_widget_token201_response_data import GenerateAWidgetToken201ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of GenerateAWidgetToken201ResponseData from a JSON string
generate_a_widget_token201_response_data_instance = GenerateAWidgetToken201ResponseData.from_json(json)
# print the JSON string representation of the object
print(GenerateAWidgetToken201ResponseData.to_json())

# convert the object into a dict
generate_a_widget_token201_response_data_dict = generate_a_widget_token201_response_data_instance.to_dict()
# create an instance of GenerateAWidgetToken201ResponseData from a dict
generate_a_widget_token201_response_data_from_dict = GenerateAWidgetToken201ResponseData.from_dict(generate_a_widget_token201_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


