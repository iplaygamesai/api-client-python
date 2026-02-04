# GetDomainDetails200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**GetDomainDetails200ResponseData**](GetDomainDetails200ResponseData.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.get_domain_details200_response import GetDomainDetails200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetDomainDetails200Response from a JSON string
get_domain_details200_response_instance = GetDomainDetails200Response.from_json(json)
# print the JSON string representation of the object
print(GetDomainDetails200Response.to_json())

# convert the object into a dict
get_domain_details200_response_dict = get_domain_details200_response_instance.to_dict()
# create an instance of GetDomainDetails200Response from a dict
get_domain_details200_response_from_dict = GetDomainDetails200Response.from_dict(get_domain_details200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


