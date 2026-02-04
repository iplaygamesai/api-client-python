# GetApiV1Producers401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**code** | **int** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_api_v1_producers401_response import GetApiV1Producers401Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetApiV1Producers401Response from a JSON string
get_api_v1_producers401_response_instance = GetApiV1Producers401Response.from_json(json)
# print the JSON string representation of the object
print(GetApiV1Producers401Response.to_json())

# convert the object into a dict
get_api_v1_producers401_response_dict = get_api_v1_producers401_response_instance.to_dict()
# create an instance of GetApiV1Producers401Response from a dict
get_api_v1_producers401_response_from_dict = GetApiV1Producers401Response.from_dict(get_api_v1_producers401_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


