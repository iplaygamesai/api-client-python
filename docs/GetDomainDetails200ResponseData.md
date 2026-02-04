# GetDomainDetails200ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**domain** | **str** |  | [optional] 
**domain_token** | **str** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**allowed_widgets** | **List[str]** |  | [optional] 
**tokens_count** | **int** |  | [optional] 
**active_tokens_count** | **int** |  | [optional] 
**created_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_domain_details200_response_data import GetDomainDetails200ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of GetDomainDetails200ResponseData from a JSON string
get_domain_details200_response_data_instance = GetDomainDetails200ResponseData.from_json(json)
# print the JSON string representation of the object
print(GetDomainDetails200ResponseData.to_json())

# convert the object into a dict
get_domain_details200_response_data_dict = get_domain_details200_response_data_instance.to_dict()
# create an instance of GetDomainDetails200ResponseData from a dict
get_domain_details200_response_data_from_dict = GetDomainDetails200ResponseData.from_dict(get_domain_details200_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


