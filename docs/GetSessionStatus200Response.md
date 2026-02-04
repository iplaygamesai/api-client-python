# GetSessionStatus200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**GetSessionStatus200ResponseData**](GetSessionStatus200ResponseData.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.get_session_status200_response import GetSessionStatus200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSessionStatus200Response from a JSON string
get_session_status200_response_instance = GetSessionStatus200Response.from_json(json)
# print the JSON string representation of the object
print(GetSessionStatus200Response.to_json())

# convert the object into a dict
get_session_status200_response_dict = get_session_status200_response_instance.to_dict()
# create an instance of GetSessionStatus200Response from a dict
get_session_status200_response_from_dict = GetSessionStatus200Response.from_dict(get_session_status200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


