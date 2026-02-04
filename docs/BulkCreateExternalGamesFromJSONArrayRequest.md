# BulkCreateExternalGamesFromJSONArrayRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**games** | [**List[CreateASingleExternalGameRequest]**](CreateASingleExternalGameRequest.md) | Must have at least 1 items. Must not have more than 1000 items. | 

## Example

```python
from iplaygames_api.models.bulk_create_external_games_from_json_array_request import BulkCreateExternalGamesFromJSONArrayRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BulkCreateExternalGamesFromJSONArrayRequest from a JSON string
bulk_create_external_games_from_json_array_request_instance = BulkCreateExternalGamesFromJSONArrayRequest.from_json(json)
# print the JSON string representation of the object
print(BulkCreateExternalGamesFromJSONArrayRequest.to_json())

# convert the object into a dict
bulk_create_external_games_from_json_array_request_dict = bulk_create_external_games_from_json_array_request_instance.to_dict()
# create an instance of BulkCreateExternalGamesFromJSONArrayRequest from a dict
bulk_create_external_games_from_json_array_request_from_dict = BulkCreateExternalGamesFromJSONArrayRequest.from_dict(bulk_create_external_games_from_json_array_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


