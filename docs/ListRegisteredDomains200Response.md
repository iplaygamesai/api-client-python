# ListRegisteredDomains200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**List[ListRegisteredDomains200ResponseDataInner]**](ListRegisteredDomains200ResponseDataInner.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.list_registered_domains200_response import ListRegisteredDomains200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListRegisteredDomains200Response from a JSON string
list_registered_domains200_response_instance = ListRegisteredDomains200Response.from_json(json)
# print the JSON string representation of the object
print(ListRegisteredDomains200Response.to_json())

# convert the object into a dict
list_registered_domains200_response_dict = list_registered_domains200_response_instance.to_dict()
# create an instance of ListRegisteredDomains200Response from a dict
list_registered_domains200_response_from_dict = ListRegisteredDomains200Response.from_dict(list_registered_domains200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


