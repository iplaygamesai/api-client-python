# GetTransactionHistory200ResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**player_id** | **str** |  | [optional] 
**game** | [**GetSessionStatus200ResponseDataGame**](GetSessionStatus200ResponseDataGame.md) |  | [optional] 
**type** | **str** |  | [optional] 
**amount** | **float** |  | [optional] 
**currency** | **str** |  | [optional] 
**balance_after** | **float** |  | [optional] 
**round_id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**created_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_transaction_history200_response_data_inner import GetTransactionHistory200ResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetTransactionHistory200ResponseDataInner from a JSON string
get_transaction_history200_response_data_inner_instance = GetTransactionHistory200ResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(GetTransactionHistory200ResponseDataInner.to_json())

# convert the object into a dict
get_transaction_history200_response_data_inner_dict = get_transaction_history200_response_data_inner_instance.to_dict()
# create an instance of GetTransactionHistory200ResponseDataInner from a dict
get_transaction_history200_response_data_inner_from_dict = GetTransactionHistory200ResponseDataInner.from_dict(get_transaction_history200_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


