# GetMultiSessionStatus404Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_multi_session_status404_response import GetMultiSessionStatus404Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetMultiSessionStatus404Response from a JSON string
get_multi_session_status404_response_instance = GetMultiSessionStatus404Response.from_json(json)
# print the JSON string representation of the object
print(GetMultiSessionStatus404Response.to_json())

# convert the object into a dict
get_multi_session_status404_response_dict = get_multi_session_status404_response_instance.to_dict()
# create an instance of GetMultiSessionStatus404Response from a dict
get_multi_session_status404_response_from_dict = GetMultiSessionStatus404Response.from_dict(get_multi_session_status404_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


