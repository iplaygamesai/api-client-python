# UpdateDomainSettings200ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**domain** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**allowed_widgets** | **List[str]** |  | [optional] 

## Example

```python
from iplaygames_api.models.update_domain_settings200_response_data import UpdateDomainSettings200ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateDomainSettings200ResponseData from a JSON string
update_domain_settings200_response_data_instance = UpdateDomainSettings200ResponseData.from_json(json)
# print the JSON string representation of the object
print(UpdateDomainSettings200ResponseData.to_json())

# convert the object into a dict
update_domain_settings200_response_data_dict = update_domain_settings200_response_data_instance.to_dict()
# create an instance of UpdateDomainSettings200ResponseData from a dict
update_domain_settings200_response_data_from_dict = UpdateDomainSettings200ResponseData.from_dict(update_domain_settings200_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


