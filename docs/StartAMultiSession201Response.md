# StartAMultiSession201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**data** | [**StartAMultiSession201ResponseData**](StartAMultiSession201ResponseData.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.start_a_multi_session201_response import StartAMultiSession201Response

# TODO update the JSON string below
json = "{}"
# create an instance of StartAMultiSession201Response from a JSON string
start_a_multi_session201_response_instance = StartAMultiSession201Response.from_json(json)
# print the JSON string representation of the object
print(StartAMultiSession201Response.to_json())

# convert the object into a dict
start_a_multi_session201_response_dict = start_a_multi_session201_response_instance.to_dict()
# create an instance of StartAMultiSession201Response from a dict
start_a_multi_session201_response_from_dict = StartAMultiSession201Response.from_dict(start_a_multi_session201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


