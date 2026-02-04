# UpdateDomainSettingsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_active** | **bool** | optional Whether the domain is active. | [optional] 
**allowed_widgets** | **List[str]** | optional List of allowed widget types. | [optional] 

## Example

```python
from iplaygames_api.models.update_domain_settings_request import UpdateDomainSettingsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateDomainSettingsRequest from a JSON string
update_domain_settings_request_instance = UpdateDomainSettingsRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateDomainSettingsRequest.to_json())

# convert the object into a dict
update_domain_settings_request_dict = update_domain_settings_request_instance.to_dict()
# create an instance of UpdateDomainSettingsRequest from a dict
update_domain_settings_request_from_dict = UpdateDomainSettingsRequest.from_dict(update_domain_settings_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


