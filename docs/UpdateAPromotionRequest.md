# UpdateAPromotionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Must not be greater than 255 characters. | [optional] 
**description** | **str** |  | [optional] 
**image_url** | **str** | Must be a valid URL. | [optional] 
**terms_and_conditions** | **str** |  | [optional] 
**ends_at** | **str** | Must be a valid date. | [optional] 
**prize_distribution** | **object** |  | [optional] 
**total_prize_pool** | **float** | Must be at least 0. | [optional] 
**winner_count** | **int** | Must be at least 1. | [optional] 
**entry_config** | **object** |  | [optional] 
**game_filter_enabled** | **bool** |  | [optional] 
**producer_filter_enabled** | **bool** |  | [optional] 
**webhook_enabled** | **bool** |  | [optional] 
**is_active** | **bool** |  | [optional] 
**is_featured** | **bool** |  | [optional] 

## Example

```python
from iplaygames_api.models.update_a_promotion_request import UpdateAPromotionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateAPromotionRequest from a JSON string
update_a_promotion_request_instance = UpdateAPromotionRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateAPromotionRequest.to_json())

# convert the object into a dict
update_a_promotion_request_dict = update_a_promotion_request_instance.to_dict()
# create an instance of UpdateAPromotionRequest from a dict
update_a_promotion_request_from_dict = UpdateAPromotionRequest.from_dict(update_a_promotion_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


