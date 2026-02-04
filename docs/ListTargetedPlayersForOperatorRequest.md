# ListTargetedPlayersForOperatorRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pool_type** | **str** |  | [optional] 
**currency** | **str** | Must be 3 characters. | [optional] 
**active_only** | **bool** |  | [optional] 
**limit** | **int** | Must be at least 1. Must not be greater than 100. | [optional] 
**offset** | **int** | Must be at least 0. | [optional] 

## Example

```python
from iplaygames_api.models.list_targeted_players_for_operator_request import ListTargetedPlayersForOperatorRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ListTargetedPlayersForOperatorRequest from a JSON string
list_targeted_players_for_operator_request_instance = ListTargetedPlayersForOperatorRequest.from_json(json)
# print the JSON string representation of the object
print(ListTargetedPlayersForOperatorRequest.to_json())

# convert the object into a dict
list_targeted_players_for_operator_request_dict = list_targeted_players_for_operator_request_instance.to_dict()
# create an instance of ListTargetedPlayersForOperatorRequest from a dict
list_targeted_players_for_operator_request_from_dict = ListTargetedPlayersForOperatorRequest.from_dict(list_targeted_players_for_operator_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


