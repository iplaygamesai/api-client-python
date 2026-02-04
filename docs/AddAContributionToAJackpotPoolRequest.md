# AddAContributionToAJackpotPoolRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_id** | **str** | Must not be greater than 100 characters. | 
**currency** | **str** | Must be 3 characters. | 
**amount** | **float** | Must be at least 0.01. Must not be greater than 10000000. | 
**type** | **str** | Max 10 million per contribution. | 
**transaction_id** | **str** | Must not be greater than 255 characters. | 
**game_id** | **int** | The &lt;code&gt;id&lt;/code&gt; of an existing record in the games table. | [optional] 
**external_game_id** | **str** | Must not be greater than 100 characters. | [optional] 
**game_session_id** | **int** | The &lt;code&gt;id&lt;/code&gt; of an existing record in the game_sessions table. | [optional] 
**metadata** | **object** |  | [optional] 

## Example

```python
from iplaygames_api.models.add_a_contribution_to_a_jackpot_pool_request import AddAContributionToAJackpotPoolRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AddAContributionToAJackpotPoolRequest from a JSON string
add_a_contribution_to_a_jackpot_pool_request_instance = AddAContributionToAJackpotPoolRequest.from_json(json)
# print the JSON string representation of the object
print(AddAContributionToAJackpotPoolRequest.to_json())

# convert the object into a dict
add_a_contribution_to_a_jackpot_pool_request_dict = add_a_contribution_to_a_jackpot_pool_request_instance.to_dict()
# create an instance of AddAContributionToAJackpotPoolRequest from a dict
add_a_contribution_to_a_jackpot_pool_request_from_dict = AddAContributionToAJackpotPoolRequest.from_dict(add_a_contribution_to_a_jackpot_pool_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


