# UpdateDomainSettings200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**UpdateDomainSettings200ResponseData**](UpdateDomainSettings200ResponseData.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.update_domain_settings200_response import UpdateDomainSettings200Response

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateDomainSettings200Response from a JSON string
update_domain_settings200_response_instance = UpdateDomainSettings200Response.from_json(json)
# print the JSON string representation of the object
print(UpdateDomainSettings200Response.to_json())

# convert the object into a dict
update_domain_settings200_response_dict = update_domain_settings200_response_instance.to_dict()
# create an instance of UpdateDomainSettings200Response from a dict
update_domain_settings200_response_from_dict = UpdateDomainSettings200Response.from_dict(update_domain_settings200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


