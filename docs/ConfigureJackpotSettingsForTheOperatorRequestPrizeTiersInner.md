# ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier** | **int** | This field is required when &lt;code&gt;prize_tiers&lt;/code&gt; is present. Must be at least 1. | [optional] 
**winner_count** | **int** | This field is required when &lt;code&gt;prize_tiers&lt;/code&gt; is present. Must be at least 1. | [optional] 
**percentage** | **float** | This field is required when &lt;code&gt;prize_tiers&lt;/code&gt; is present. Must be at least 0.01. Must not be greater than 100. | [optional] 

## Example

```python
from iplaygames_api.models.configure_jackpot_settings_for_the_operator_request_prize_tiers_inner import ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner from a JSON string
configure_jackpot_settings_for_the_operator_request_prize_tiers_inner_instance = ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner.from_json(json)
# print the JSON string representation of the object
print(ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner.to_json())

# convert the object into a dict
configure_jackpot_settings_for_the_operator_request_prize_tiers_inner_dict = configure_jackpot_settings_for_the_operator_request_prize_tiers_inner_instance.to_dict()
# create an instance of ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner from a dict
configure_jackpot_settings_for_the_operator_request_prize_tiers_inner_from_dict = ConfigureJackpotSettingsForTheOperatorRequestPrizeTiersInner.from_dict(configure_jackpot_settings_for_the_operator_request_prize_tiers_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


