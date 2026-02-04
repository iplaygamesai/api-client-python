# CreateASingleExternalGameRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_game_id** | **str** | Must not be greater than 100 characters. | 
**name** | **str** | Must not be greater than 255 characters. | 
**producer_name** | **str** | Must not be greater than 255 characters. | [optional] 
**image_url** | **str** | Must be a valid URL. Must not be greater than 500 characters. | [optional] 
**metadata** | **object** |  | [optional] 

## Example

```python
from iplaygames_api.models.create_a_single_external_game_request import CreateASingleExternalGameRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateASingleExternalGameRequest from a JSON string
create_a_single_external_game_request_instance = CreateASingleExternalGameRequest.from_json(json)
# print the JSON string representation of the object
print(CreateASingleExternalGameRequest.to_json())

# convert the object into a dict
create_a_single_external_game_request_dict = create_a_single_external_game_request_instance.to_dict()
# create an instance of CreateASingleExternalGameRequest from a dict
create_a_single_external_game_request_from_dict = CreateASingleExternalGameRequest.from_dict(create_a_single_external_game_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


