# ListOperatorsJackpotPoolsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** | Must be 3 characters. | [optional] 
**status** | **str** |  | [optional] 
**pool_type** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.list_operators_jackpot_pools_request import ListOperatorsJackpotPoolsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ListOperatorsJackpotPoolsRequest from a JSON string
list_operators_jackpot_pools_request_instance = ListOperatorsJackpotPoolsRequest.from_json(json)
# print the JSON string representation of the object
print(ListOperatorsJackpotPoolsRequest.to_json())

# convert the object into a dict
list_operators_jackpot_pools_request_dict = list_operators_jackpot_pools_request_instance.to_dict()
# create an instance of ListOperatorsJackpotPoolsRequest from a dict
list_operators_jackpot_pools_request_from_dict = ListOperatorsJackpotPoolsRequest.from_dict(list_operators_jackpot_pools_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


