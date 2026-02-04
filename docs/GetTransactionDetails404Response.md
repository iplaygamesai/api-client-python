# GetTransactionDetails404Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_transaction_details404_response import GetTransactionDetails404Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTransactionDetails404Response from a JSON string
get_transaction_details404_response_instance = GetTransactionDetails404Response.from_json(json)
# print the JSON string representation of the object
print(GetTransactionDetails404Response.to_json())

# convert the object into a dict
get_transaction_details404_response_dict = get_transaction_details404_response_instance.to_dict()
# create an instance of GetTransactionDetails404Response from a dict
get_transaction_details404_response_from_dict = GetTransactionDetails404Response.from_dict(get_transaction_details404_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


