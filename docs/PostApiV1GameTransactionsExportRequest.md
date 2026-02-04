# PostApiV1GameTransactionsExportRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | **str** |  | 
**from_date** | **str** | Must be a valid date. | 
**to_date** | **str** | Must be a valid date. Must be a date after or equal to &lt;code&gt;from_date&lt;/code&gt;. | 
**player_id** | **str** |  | [optional] 
**game_id** | **int** | The &lt;code&gt;id&lt;/code&gt; of an existing record in the games table. | [optional] 
**type** | **str** |  | [optional] 
**include_summary** | **bool** |  | [optional] 
**var_async** | **bool** |  | [optional] 

## Example

```python
from iplaygames_api.models.post_api_v1_game_transactions_export_request import PostApiV1GameTransactionsExportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PostApiV1GameTransactionsExportRequest from a JSON string
post_api_v1_game_transactions_export_request_instance = PostApiV1GameTransactionsExportRequest.from_json(json)
# print the JSON string representation of the object
print(PostApiV1GameTransactionsExportRequest.to_json())

# convert the object into a dict
post_api_v1_game_transactions_export_request_dict = post_api_v1_game_transactions_export_request_instance.to_dict()
# create an instance of PostApiV1GameTransactionsExportRequest from a dict
post_api_v1_game_transactions_export_request_from_dict = PostApiV1GameTransactionsExportRequest.from_dict(post_api_v1_game_transactions_export_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


