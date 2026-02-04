# ManageGamesForAPromotionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_ids** | **List[int]** | The &lt;code&gt;id&lt;/code&gt; of an existing record in the games table. | [optional] 

## Example

```python
from iplaygames_api.models.manage_games_for_a_promotion_request import ManageGamesForAPromotionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ManageGamesForAPromotionRequest from a JSON string
manage_games_for_a_promotion_request_instance = ManageGamesForAPromotionRequest.from_json(json)
# print the JSON string representation of the object
print(ManageGamesForAPromotionRequest.to_json())

# convert the object into a dict
manage_games_for_a_promotion_request_dict = manage_games_for_a_promotion_request_instance.to_dict()
# create an instance of ManageGamesForAPromotionRequest from a dict
manage_games_for_a_promotion_request_from_dict = ManageGamesForAPromotionRequest.from_dict(manage_games_for_a_promotion_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


