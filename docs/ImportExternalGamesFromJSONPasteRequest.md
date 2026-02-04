# ImportExternalGamesFromJSONPasteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**games** | [**List[ImportExternalGamesFromJSONPasteRequestGamesInner]**](ImportExternalGamesFromJSONPasteRequestGamesInner.md) | Must have at least 1 items. Must not have more than 1000 items. | 

## Example

```python
from iplaygames_api.models.import_external_games_from_json_paste_request import ImportExternalGamesFromJSONPasteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ImportExternalGamesFromJSONPasteRequest from a JSON string
import_external_games_from_json_paste_request_instance = ImportExternalGamesFromJSONPasteRequest.from_json(json)
# print the JSON string representation of the object
print(ImportExternalGamesFromJSONPasteRequest.to_json())

# convert the object into a dict
import_external_games_from_json_paste_request_dict = import_external_games_from_json_paste_request_instance.to_dict()
# create an instance of ImportExternalGamesFromJSONPasteRequest from a dict
import_external_games_from_json_paste_request_from_dict = ImportExternalGamesFromJSONPasteRequest.from_dict(import_external_games_from_json_paste_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


