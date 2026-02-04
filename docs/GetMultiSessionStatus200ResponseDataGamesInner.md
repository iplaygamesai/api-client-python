# GetMultiSessionStatus200ResponseDataGamesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **int** |  | [optional] 
**game_name** | **str** |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_multi_session_status200_response_data_games_inner import GetMultiSessionStatus200ResponseDataGamesInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetMultiSessionStatus200ResponseDataGamesInner from a JSON string
get_multi_session_status200_response_data_games_inner_instance = GetMultiSessionStatus200ResponseDataGamesInner.from_json(json)
# print the JSON string representation of the object
print(GetMultiSessionStatus200ResponseDataGamesInner.to_json())

# convert the object into a dict
get_multi_session_status200_response_data_games_inner_dict = get_multi_session_status200_response_data_games_inner_instance.to_dict()
# create an instance of GetMultiSessionStatus200ResponseDataGamesInner from a dict
get_multi_session_status200_response_data_games_inner_from_dict = GetMultiSessionStatus200ResponseDataGamesInner.from_dict(get_multi_session_status200_response_data_games_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


