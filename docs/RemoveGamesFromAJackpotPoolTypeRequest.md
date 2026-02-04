# RemoveGamesFromAJackpotPoolTypeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pool_type** | **str** |  | 
**game_ids** | **List[int]** |  | [optional] 

## Example

```python
from iplaygames_api.models.remove_games_from_a_jackpot_pool_type_request import RemoveGamesFromAJackpotPoolTypeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RemoveGamesFromAJackpotPoolTypeRequest from a JSON string
remove_games_from_a_jackpot_pool_type_request_instance = RemoveGamesFromAJackpotPoolTypeRequest.from_json(json)
# print the JSON string representation of the object
print(RemoveGamesFromAJackpotPoolTypeRequest.to_json())

# convert the object into a dict
remove_games_from_a_jackpot_pool_type_request_dict = remove_games_from_a_jackpot_pool_type_request_instance.to_dict()
# create an instance of RemoveGamesFromAJackpotPoolTypeRequest from a dict
remove_games_from_a_jackpot_pool_type_request_from_dict = RemoveGamesFromAJackpotPoolTypeRequest.from_dict(remove_games_from_a_jackpot_pool_type_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


