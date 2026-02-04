# AddGamesToAJackpotPoolTypeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pool_type** | **str** |  | 
**game_ids** | **List[int]** |  | [optional] 

## Example

```python
from iplaygames_api.models.add_games_to_a_jackpot_pool_type_request import AddGamesToAJackpotPoolTypeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AddGamesToAJackpotPoolTypeRequest from a JSON string
add_games_to_a_jackpot_pool_type_request_instance = AddGamesToAJackpotPoolTypeRequest.from_json(json)
# print the JSON string representation of the object
print(AddGamesToAJackpotPoolTypeRequest.to_json())

# convert the object into a dict
add_games_to_a_jackpot_pool_type_request_dict = add_games_to_a_jackpot_pool_type_request_instance.to_dict()
# create an instance of AddGamesToAJackpotPoolTypeRequest from a dict
add_games_to_a_jackpot_pool_type_request_from_dict = AddGamesToAJackpotPoolTypeRequest.from_dict(add_games_to_a_jackpot_pool_type_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


