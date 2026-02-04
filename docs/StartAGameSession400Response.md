# StartAGameSession400Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.start_a_game_session400_response import StartAGameSession400Response

# TODO update the JSON string below
json = "{}"
# create an instance of StartAGameSession400Response from a JSON string
start_a_game_session400_response_instance = StartAGameSession400Response.from_json(json)
# print the JSON string representation of the object
print(StartAGameSession400Response.to_json())

# convert the object into a dict
start_a_game_session400_response_dict = start_a_game_session400_response_instance.to_dict()
# create an instance of StartAGameSession400Response from a dict
start_a_game_session400_response_from_dict = StartAGameSession400Response.from_dict(start_a_game_session400_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


