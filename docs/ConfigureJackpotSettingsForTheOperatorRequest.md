# ConfigureJackpotSettingsForTheOperatorRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_enabled** | **bool** |  | [optional] 
**pool_types** | **List[str]** |  | [optional] 
**casino_cut_percentage** | **float** | Must be at least 0. Must not be greater than 0.9. | [optional] 
**winner_count** | **int** | Must be at least 1. Must not be greater than 10000. | [optional] 
**distribution_method** | **str** |  | [optional] 
**weight_calculation** | **str** |  | [optional] 
**prize_tiers** | [**List[ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner]**](ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner.md) |  | [optional] 
**game_filter_enabled** | **bool** |  | [optional] 
**webhook_enabled** | **bool** |  | [optional] 
**reminder_hours_before** | **int** | Must be at least 1. Must not be greater than 168. | [optional] 

## Example

```python
from iplaygames_api.models.configure_jackpot_settings_for_the_operator_request import ConfigureJackpotSettingsForTheOperatorRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigureJackpotSettingsForTheOperatorRequest from a JSON string
configure_jackpot_settings_for_the_operator_request_instance = ConfigureJackpotSettingsForTheOperatorRequest.from_json(json)
# print the JSON string representation of the object
print(ConfigureJackpotSettingsForTheOperatorRequest.to_json())

# convert the object into a dict
configure_jackpot_settings_for_the_operator_request_dict = configure_jackpot_settings_for_the_operator_request_instance.to_dict()
# create an instance of ConfigureJackpotSettingsForTheOperatorRequest from a dict
configure_jackpot_settings_for_the_operator_request_from_dict = ConfigureJackpotSettingsForTheOperatorRequest.from_dict(configure_jackpot_settings_for_the_operator_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


