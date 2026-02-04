# ListExternalGamesForOperatorRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search** | **str** | Must not be greater than 255 characters. | [optional] 
**producer_name** | **str** | Must not be greater than 255 characters. | [optional] 
**is_active** | **bool** |  | [optional] 
**per_page** | **int** | Must be at least 1. Must not be greater than 100. | [optional] 

## Example

```python
from iplaygames_api.models.list_external_games_for_operator_request import ListExternalGamesForOperatorRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ListExternalGamesForOperatorRequest from a JSON string
list_external_games_for_operator_request_instance = ListExternalGamesForOperatorRequest.from_json(json)
# print the JSON string representation of the object
print(ListExternalGamesForOperatorRequest.to_json())

# convert the object into a dict
list_external_games_for_operator_request_dict = list_external_games_for_operator_request_instance.to_dict()
# create an instance of ListExternalGamesForOperatorRequest from a dict
list_external_games_for_operator_request_from_dict = ListExternalGamesForOperatorRequest.from_dict(list_external_games_for_operator_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


