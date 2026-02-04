# StartAGameSessionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **int** | The ID of the game to start. | 
**player_id** | **str** | The player&#39;s ID in your system. | 
**currency** | **str** | Three-letter currency code (ISO 4217). | 
**ip_address** | **str** | The player&#39;s IP address. | 
**country_code** | **str** | Two-letter country code (ISO 3166-1 alpha-2). | 
**return_url** | **str** | optional URL to redirect the player after game ends. | [optional] 
**locale** | **str** | optional Player&#39;s language preference (ISO 639-1). | [optional] 
**provider** | **str** | optional Provider slug to use for this session. Requires can_override_provider enabled. | [optional] 
**freespin_id** | **str** | optional Free spin bonus ID. | [optional] 
**freespin_count** | **int** | optional Number of free spins. | [optional] 
**freespin_bet_amount** | [**Numeric**](Numeric.md) | optional Bet amount per free spin. | [optional] 
**expire_days** | **int** | optional Free spin expiration in days (1-30). | [optional] 
**device** | **str** | optional Device type (desktop, mobile). | [optional] 

## Example

```python
from iplaygames_api.models.start_a_game_session_request import StartAGameSessionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StartAGameSessionRequest from a JSON string
start_a_game_session_request_instance = StartAGameSessionRequest.from_json(json)
# print the JSON string representation of the object
print(StartAGameSessionRequest.to_json())

# convert the object into a dict
start_a_game_session_request_dict = start_a_game_session_request_instance.to_dict()
# create an instance of StartAGameSessionRequest from a dict
start_a_game_session_request_from_dict = StartAGameSessionRequest.from_dict(start_a_game_session_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


