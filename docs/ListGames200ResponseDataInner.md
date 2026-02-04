# ListGames200ResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**title** | **str** |  | [optional] 
**producer** | **str** |  | [optional] 
**category** | **str** |  | [optional] 
**type** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**currencies_supported** | **List[str]** |  | [optional] 
**countries_supported** | **List[str]** |  | [optional] 
**has_demo** | **bool** |  | [optional] 
**has_freespins** | **bool** |  | [optional] 

## Example

```python
from iplaygames_api.models.list_games200_response_data_inner import ListGames200ResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListGames200ResponseDataInner from a JSON string
list_games200_response_data_inner_instance = ListGames200ResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(ListGames200ResponseDataInner.to_json())

# convert the object into a dict
list_games200_response_data_inner_dict = list_games200_response_data_inner_instance.to_dict()
# create an instance of ListGames200ResponseDataInner from a dict
list_games200_response_data_inner_from_dict = ListGames200ResponseDataInner.from_dict(list_games200_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


