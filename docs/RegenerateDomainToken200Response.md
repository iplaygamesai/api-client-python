# RegenerateDomainToken200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**RegenerateDomainToken200ResponseData**](RegenerateDomainToken200ResponseData.md) |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.regenerate_domain_token200_response import RegenerateDomainToken200Response

# TODO update the JSON string below
json = "{}"
# create an instance of RegenerateDomainToken200Response from a JSON string
regenerate_domain_token200_response_instance = RegenerateDomainToken200Response.from_json(json)
# print the JSON string representation of the object
print(RegenerateDomainToken200Response.to_json())

# convert the object into a dict
regenerate_domain_token200_response_dict = regenerate_domain_token200_response_instance.to_dict()
# create an instance of RegenerateDomainToken200Response from a dict
regenerate_domain_token200_response_from_dict = RegenerateDomainToken200Response.from_dict(regenerate_domain_token200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


