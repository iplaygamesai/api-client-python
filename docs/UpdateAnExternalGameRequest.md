# UpdateAnExternalGameRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_game_id** | **str** | Must not be greater than 100 characters. | [optional] 
**name** | **str** | Must not be greater than 255 characters. | [optional] 
**producer_name** | **str** | Must not be greater than 255 characters. | [optional] 
**image_url** | **str** | Must be a valid URL. Must not be greater than 500 characters. | [optional] 
**metadata** | **object** |  | [optional] 
**is_active** | **bool** |  | [optional] 

## Example

```python
from iplaygames_api.models.update_an_external_game_request import UpdateAnExternalGameRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateAnExternalGameRequest from a JSON string
update_an_external_game_request_instance = UpdateAnExternalGameRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateAnExternalGameRequest.to_json())

# convert the object into a dict
update_an_external_game_request_dict = update_an_external_game_request_instance.to_dict()
# create an instance of UpdateAnExternalGameRequest from a dict
update_an_external_game_request_from_dict = UpdateAnExternalGameRequest.from_dict(update_an_external_game_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


