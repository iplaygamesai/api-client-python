# ConfigureLiveModeSettingsForAPoolRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_live_mode** | **bool** |  | 
**live_mode_window_seconds** | **int** | Must be at least 10. Must not be greater than 300. | [optional] 

## Example

```python
from iplaygames_api.models.configure_live_mode_settings_for_a_pool_request import ConfigureLiveModeSettingsForAPoolRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigureLiveModeSettingsForAPoolRequest from a JSON string
configure_live_mode_settings_for_a_pool_request_instance = ConfigureLiveModeSettingsForAPoolRequest.from_json(json)
# print the JSON string representation of the object
print(ConfigureLiveModeSettingsForAPoolRequest.to_json())

# convert the object into a dict
configure_live_mode_settings_for_a_pool_request_dict = configure_live_mode_settings_for_a_pool_request_instance.to_dict()
# create an instance of ConfigureLiveModeSettingsForAPoolRequest from a dict
configure_live_mode_settings_for_a_pool_request_from_dict = ConfigureLiveModeSettingsForAPoolRequest.from_dict(configure_live_mode_settings_for_a_pool_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


