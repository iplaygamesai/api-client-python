# CreateAStandaloneFreespinRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_id** | **int** | The internal game ID. | 
**player_id** | **str** | The player&#39;s ID in your system. | 
**currency** | **str** | Three-letter currency code (ISO 4217). | 
**freespin_id** | **str** | Your unique identifier for this freespin campaign. | 
**freespin_count** | **int** | Number of free spins to award (1-1000). | 
**freespin_bet_amount** | [**Numeric**](Numeric.md) | optional Bet amount per free spin (0.01-1000). | [optional] 
**expire_days** | **int** | optional Expiration in days, default 7, max 30. | [optional] 
**provider** | **str** | optional Specific provider slug to use. | [optional] 

## Example

```python
from iplaygames_api.models.create_a_standalone_freespin_request import CreateAStandaloneFreespinRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAStandaloneFreespinRequest from a JSON string
create_a_standalone_freespin_request_instance = CreateAStandaloneFreespinRequest.from_json(json)
# print the JSON string representation of the object
print(CreateAStandaloneFreespinRequest.to_json())

# convert the object into a dict
create_a_standalone_freespin_request_dict = create_a_standalone_freespin_request_instance.to_dict()
# create an instance of CreateAStandaloneFreespinRequest from a dict
create_a_standalone_freespin_request_from_dict = CreateAStandaloneFreespinRequest.from_dict(create_a_standalone_freespin_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


