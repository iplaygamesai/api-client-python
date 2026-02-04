# RemoveADomain200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.remove_a_domain200_response import RemoveADomain200Response

# TODO update the JSON string below
json = "{}"
# create an instance of RemoveADomain200Response from a JSON string
remove_a_domain200_response_instance = RemoveADomain200Response.from_json(json)
# print the JSON string representation of the object
print(RemoveADomain200Response.to_json())

# convert the object into a dict
remove_a_domain200_response_dict = remove_a_domain200_response_instance.to_dict()
# create an instance of RemoveADomain200Response from a dict
remove_a_domain200_response_from_dict = RemoveADomain200Response.from_dict(remove_a_domain200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


