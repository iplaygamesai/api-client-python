# EndMultiSession200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.end_multi_session200_response import EndMultiSession200Response

# TODO update the JSON string below
json = "{}"
# create an instance of EndMultiSession200Response from a JSON string
end_multi_session200_response_instance = EndMultiSession200Response.from_json(json)
# print the JSON string representation of the object
print(EndMultiSession200Response.to_json())

# convert the object into a dict
end_multi_session200_response_dict = end_multi_session200_response_instance.to_dict()
# create an instance of EndMultiSession200Response from a dict
end_multi_session200_response_from_dict = EndMultiSession200Response.from_dict(end_multi_session200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


