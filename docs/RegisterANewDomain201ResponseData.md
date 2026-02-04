# RegisterANewDomain201ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**domain** | **str** |  | [optional] 
**domain_token** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**allowed_widgets** | **List[str]** |  | [optional] 
**created_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.register_a_new_domain201_response_data import RegisterANewDomain201ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterANewDomain201ResponseData from a JSON string
register_a_new_domain201_response_data_instance = RegisterANewDomain201ResponseData.from_json(json)
# print the JSON string representation of the object
print(RegisterANewDomain201ResponseData.to_json())

# convert the object into a dict
register_a_new_domain201_response_data_dict = register_a_new_domain201_response_data_instance.to_dict()
# create an instance of RegisterANewDomain201ResponseData from a dict
register_a_new_domain201_response_data_from_dict = RegisterANewDomain201ResponseData.from_dict(register_a_new_domain201_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


