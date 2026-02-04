# GetMultiSessionStatus200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**GetMultiSessionStatus200ResponseData**](GetMultiSessionStatus200ResponseData.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.get_multi_session_status200_response import GetMultiSessionStatus200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetMultiSessionStatus200Response from a JSON string
get_multi_session_status200_response_instance = GetMultiSessionStatus200Response.from_json(json)
# print the JSON string representation of the object
print(GetMultiSessionStatus200Response.to_json())

# convert the object into a dict
get_multi_session_status200_response_dict = get_multi_session_status200_response_instance.to_dict()
# create an instance of GetMultiSessionStatus200Response from a dict
get_multi_session_status200_response_from_dict = GetMultiSessionStatus200Response.from_dict(get_multi_session_status200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


