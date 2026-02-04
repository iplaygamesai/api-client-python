# CreateATargetedPlayerConfigurationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_id** | **str** | Must not be greater than 100 characters. | 
**pool_type** | **str** |  | 
**currency** | **str** | Must be 3 characters. | 
**threshold_amount** | **float** | Must be at least 1. | 
**threshold_variance** | **float** | Must be at least 0. | [optional] 
**metadata** | **object** |  | [optional] 

## Example

```python
from iplaygames_api.models.create_a_targeted_player_configuration_request import CreateATargetedPlayerConfigurationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateATargetedPlayerConfigurationRequest from a JSON string
create_a_targeted_player_configuration_request_instance = CreateATargetedPlayerConfigurationRequest.from_json(json)
# print the JSON string representation of the object
print(CreateATargetedPlayerConfigurationRequest.to_json())

# convert the object into a dict
create_a_targeted_player_configuration_request_dict = create_a_targeted_player_configuration_request_instance.to_dict()
# create an instance of CreateATargetedPlayerConfigurationRequest from a dict
create_a_targeted_player_configuration_request_from_dict = CreateATargetedPlayerConfigurationRequest.from_dict(create_a_targeted_player_configuration_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


