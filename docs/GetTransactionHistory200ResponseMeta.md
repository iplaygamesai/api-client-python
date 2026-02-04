# GetTransactionHistory200ResponseMeta


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**summary** | [**GetTransactionHistory200ResponseMetaSummary**](GetTransactionHistory200ResponseMetaSummary.md) |  | [optional] 

## Example

```python
from iplaygames_api.models.get_transaction_history200_response_meta import GetTransactionHistory200ResponseMeta

# TODO update the JSON string below
json = "{}"
# create an instance of GetTransactionHistory200ResponseMeta from a JSON string
get_transaction_history200_response_meta_instance = GetTransactionHistory200ResponseMeta.from_json(json)
# print the JSON string representation of the object
print(GetTransactionHistory200ResponseMeta.to_json())

# convert the object into a dict
get_transaction_history200_response_meta_dict = get_transaction_history200_response_meta_instance.to_dict()
# create an instance of GetTransactionHistory200ResponseMeta from a dict
get_transaction_history200_response_meta_from_dict = GetTransactionHistory200ResponseMeta.from_dict(get_transaction_history200_response_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


