# ListRegisteredDomains200ResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**domain** | **str** |  | [optional] 
**domain_token** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**allowed_widgets** | **List[str]** |  | [optional] 
**tokens_count** | **int** |  | [optional] 
**created_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.list_registered_domains200_response_data_inner import ListRegisteredDomains200ResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListRegisteredDomains200ResponseDataInner from a JSON string
list_registered_domains200_response_data_inner_instance = ListRegisteredDomains200ResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(ListRegisteredDomains200ResponseDataInner.to_json())

# convert the object into a dict
list_registered_domains200_response_data_inner_dict = list_registered_domains200_response_data_inner_instance.to_dict()
# create an instance of ListRegisteredDomains200ResponseDataInner from a dict
list_registered_domains200_response_data_inner_from_dict = ListRegisteredDomains200ResponseDataInner.from_dict(list_registered_domains200_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


