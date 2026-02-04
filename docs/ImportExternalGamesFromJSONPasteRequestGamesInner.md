# ImportExternalGamesFromJSONPasteRequestGamesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_game_id** | **str** | Must not be greater than 100 characters. | 
**name** | **str** | Must not be greater than 255 characters. | 
**producer_name** | **str** | Must not be greater than 255 characters. | [optional] 
**image_url** | **str** | Must be a valid URL. Must not be greater than 500 characters. | [optional] 

## Example

```python
from iplaygames_api.models.import_external_games_from_json_paste_request_games_inner import ImportExternalGamesFromJSONPasteRequestGamesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ImportExternalGamesFromJSONPasteRequestGamesInner from a JSON string
import_external_games_from_json_paste_request_games_inner_instance = ImportExternalGamesFromJSONPasteRequestGamesInner.from_json(json)
# print the JSON string representation of the object
print(ImportExternalGamesFromJSONPasteRequestGamesInner.to_json())

# convert the object into a dict
import_external_games_from_json_paste_request_games_inner_dict = import_external_games_from_json_paste_request_games_inner_instance.to_dict()
# create an instance of ImportExternalGamesFromJSONPasteRequestGamesInner from a dict
import_external_games_from_json_paste_request_games_inner_from_dict = ImportExternalGamesFromJSONPasteRequestGamesInner.from_dict(import_external_games_from_json_paste_request_games_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


