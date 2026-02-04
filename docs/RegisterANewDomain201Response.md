# RegisterANewDomain201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**RegisterANewDomain201ResponseData**](RegisterANewDomain201ResponseData.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.register_a_new_domain201_response import RegisterANewDomain201Response

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterANewDomain201Response from a JSON string
register_a_new_domain201_response_instance = RegisterANewDomain201Response.from_json(json)
# print the JSON string representation of the object
print(RegisterANewDomain201Response.to_json())

# convert the object into a dict
register_a_new_domain201_response_dict = register_a_new_domain201_response_instance.to_dict()
# create an instance of RegisterANewDomain201Response from a dict
register_a_new_domain201_response_from_dict = RegisterANewDomain201Response.from_dict(register_a_new_domain201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


