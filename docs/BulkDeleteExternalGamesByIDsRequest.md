# BulkDeleteExternalGamesByIDsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | **List[int]** |  | [optional] 

## Example

```python
from iplaygames_api.models.bulk_delete_external_games_by_ids_request import BulkDeleteExternalGamesByIDsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BulkDeleteExternalGamesByIDsRequest from a JSON string
bulk_delete_external_games_by_ids_request_instance = BulkDeleteExternalGamesByIDsRequest.from_json(json)
# print the JSON string representation of the object
print(BulkDeleteExternalGamesByIDsRequest.to_json())

# convert the object into a dict
bulk_delete_external_games_by_ids_request_dict = bulk_delete_external_games_by_ids_request_instance.to_dict()
# create an instance of BulkDeleteExternalGamesByIDsRequest from a dict
bulk_delete_external_games_by_ids_request_from_dict = BulkDeleteExternalGamesByIDsRequest.from_dict(bulk_delete_external_games_by_ids_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


