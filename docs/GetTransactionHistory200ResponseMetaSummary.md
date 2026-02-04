# GetTransactionHistory200ResponseMetaSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_bets** | **float** |  | [optional] 
**total_wins** | **float** |  | [optional] 
**net_result** | **float** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_transaction_history200_response_meta_summary import GetTransactionHistory200ResponseMetaSummary

# TODO update the JSON string below
json = "{}"
# create an instance of GetTransactionHistory200ResponseMetaSummary from a JSON string
get_transaction_history200_response_meta_summary_instance = GetTransactionHistory200ResponseMetaSummary.from_json(json)
# print the JSON string representation of the object
print(GetTransactionHistory200ResponseMetaSummary.to_json())

# convert the object into a dict
get_transaction_history200_response_meta_summary_dict = get_transaction_history200_response_meta_summary_instance.to_dict()
# create an instance of GetTransactionHistory200ResponseMetaSummary from a dict
get_transaction_history200_response_meta_summary_from_dict = GetTransactionHistory200ResponseMetaSummary.from_dict(get_transaction_history200_response_meta_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


