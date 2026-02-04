# ListWidgetTokens200ResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**domain** | **str** |  | [optional] 
**widget_type** | **str** |  | [optional] 
**player_id** | **str** |  | [optional] 
**currency** | **str** |  | [optional] 
**allowed_pool_types** | **List[str]** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**expires_at** | **str** |  | [optional] 
**last_used_at** | **str** |  | [optional] 
**request_count** | **int** |  | [optional] 
**created_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.list_widget_tokens200_response_data_inner import ListWidgetTokens200ResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListWidgetTokens200ResponseDataInner from a JSON string
list_widget_tokens200_response_data_inner_instance = ListWidgetTokens200ResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(ListWidgetTokens200ResponseDataInner.to_json())

# convert the object into a dict
list_widget_tokens200_response_data_inner_dict = list_widget_tokens200_response_data_inner_instance.to_dict()
# create an instance of ListWidgetTokens200ResponseDataInner from a dict
list_widget_tokens200_response_data_inner_from_dict = ListWidgetTokens200ResponseDataInner.from_dict(list_widget_tokens200_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


