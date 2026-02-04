# BulkRevokeTokensRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token_ids** | **List[str]** | Array of token IDs to revoke. | 

## Example

```python
from iplaygames_api.models.bulk_revoke_tokens_request import BulkRevokeTokensRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BulkRevokeTokensRequest from a JSON string
bulk_revoke_tokens_request_instance = BulkRevokeTokensRequest.from_json(json)
# print the JSON string representation of the object
print(BulkRevokeTokensRequest.to_json())

# convert the object into a dict
bulk_revoke_tokens_request_dict = bulk_revoke_tokens_request_instance.to_dict()
# create an instance of BulkRevokeTokensRequest from a dict
bulk_revoke_tokens_request_from_dict = BulkRevokeTokensRequest.from_dict(bulk_revoke_tokens_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


