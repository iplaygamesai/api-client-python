# GetMultiSessionStatus200ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**total_games** | **int** |  | [optional] 
**active_sessions** | **int** |  | [optional] 
**current_index** | **int** |  | [optional] 
**games** | [**List[GetMultiSessionStatus200ResponseDataGamesInner]**](GetMultiSessionStatus200ResponseDataGamesInner.md) |  | [optional] 
**expires_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_multi_session_status200_response_data import GetMultiSessionStatus200ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of GetMultiSessionStatus200ResponseData from a JSON string
get_multi_session_status200_response_data_instance = GetMultiSessionStatus200ResponseData.from_json(json)
# print the JSON string representation of the object
print(GetMultiSessionStatus200ResponseData.to_json())

# convert the object into a dict
get_multi_session_status200_response_data_dict = get_multi_session_status200_response_data_instance.to_dict()
# create an instance of GetMultiSessionStatus200ResponseData from a dict
get_multi_session_status200_response_data_from_dict = GetMultiSessionStatus200ResponseData.from_dict(get_multi_session_status200_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


