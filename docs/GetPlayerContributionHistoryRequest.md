# GetPlayerContributionHistoryRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_id** | **str** | Must not be greater than 100 characters. | 
**currency** | **str** | Must be 3 characters. | [optional] 
**limit** | **int** | Must be at least 1. Must not be greater than 100. | [optional] 
**offset** | **int** | Must be at least 0. | [optional] 

## Example

```python
from iplaygames_api.models.get_player_contribution_history_request import GetPlayerContributionHistoryRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GetPlayerContributionHistoryRequest from a JSON string
get_player_contribution_history_request_instance = GetPlayerContributionHistoryRequest.from_json(json)
# print the JSON string representation of the object
print(GetPlayerContributionHistoryRequest.to_json())

# convert the object into a dict
get_player_contribution_history_request_dict = get_player_contribution_history_request_instance.to_dict()
# create an instance of GetPlayerContributionHistoryRequest from a dict
get_player_contribution_history_request_from_dict = GetPlayerContributionHistoryRequest.from_dict(get_player_contribution_history_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


