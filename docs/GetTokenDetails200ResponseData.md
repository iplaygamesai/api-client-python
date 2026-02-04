# GetTokenDetails200ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**domain** | **str** |  | [optional] 
**widget_type** | **str** |  | [optional] 
**player_id** | **str** |  | [optional] 
**currency** | **str** |  | [optional] 
**allowed_pool_types** | **List[str]** |  | [optional] 
**configuration** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**is_valid** | **bool** |  | [optional] 
**expires_at** | **str** |  | [optional] 
**last_used_at** | **str** |  | [optional] 
**request_count** | **int** |  | [optional] 
**created_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_token_details200_response_data import GetTokenDetails200ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenDetails200ResponseData from a JSON string
get_token_details200_response_data_instance = GetTokenDetails200ResponseData.from_json(json)
# print the JSON string representation of the object
print(GetTokenDetails200ResponseData.to_json())

# convert the object into a dict
get_token_details200_response_data_dict = get_token_details200_response_data_instance.to_dict()
# create an instance of GetTokenDetails200ResponseData from a dict
get_token_details200_response_data_from_dict = GetTokenDetails200ResponseData.from_dict(get_token_details200_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


