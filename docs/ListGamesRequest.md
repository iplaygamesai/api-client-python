# ListGamesRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search** | **str** | Must not be greater than 255 characters. | [optional] 
**producer_id** | **int** | The &lt;code&gt;id&lt;/code&gt; of an existing record in the game_producers table. | [optional] 
**provider** | **str** | The &lt;code&gt;slug&lt;/code&gt; of an existing record in the providers table. | [optional] 
**type** | **str** |  | [optional] 
**per_page** | **str** | Must match the regex /^(all. | [optional] 

## Example

```python
from iplaygames_api.models.list_games_request import ListGamesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ListGamesRequest from a JSON string
list_games_request_instance = ListGamesRequest.from_json(json)
# print the JSON string representation of the object
print(ListGamesRequest.to_json())

# convert the object into a dict
list_games_request_dict = list_games_request_instance.to_dict()
# create an instance of ListGamesRequest from a dict
list_games_request_from_dict = ListGamesRequest.from_dict(list_games_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


