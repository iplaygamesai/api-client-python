# CreateANewPromotionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Must not be greater than 255 characters. | 
**description** | **str** |  | [optional] 
**image_url** | **str** | Must be a valid URL. | [optional] 
**terms_and_conditions** | **str** |  | [optional] 
**promotion_type** | **str** |  | 
**cycle_type** | **str** |  | 
**starts_at** | **str** | Must be a valid date. | [optional] 
**ends_at** | **str** | Must be a valid date. Must be a date after &lt;code&gt;starts_at&lt;/code&gt;. | [optional] 
**timezone** | **str** |  | [optional] 
**prize_distribution** | **object** |  | [optional] 
**total_prize_pool** | **float** | Must be at least 0. | [optional] 
**prize_currency** | **str** | Must be 3 characters. | [optional] 
**winner_count** | **int** | Must be at least 1. | [optional] 
**entry_config** | **object** |  | [optional] 
**game_filter_enabled** | **bool** |  | [optional] 
**producer_filter_enabled** | **bool** |  | [optional] 
**webhook_enabled** | **bool** |  | [optional] 
**is_featured** | **bool** |  | [optional] 
**game_ids** | **List[int]** | The &lt;code&gt;id&lt;/code&gt; of an existing record in the games table. | [optional] 
**producer_ids** | **List[int]** | The &lt;code&gt;id&lt;/code&gt; of an existing record in the producers table. | [optional] 

## Example

```python
from iplaygames_api.models.create_a_new_promotion_request import CreateANewPromotionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateANewPromotionRequest from a JSON string
create_a_new_promotion_request_instance = CreateANewPromotionRequest.from_json(json)
# print the JSON string representation of the object
print(CreateANewPromotionRequest.to_json())

# convert the object into a dict
create_a_new_promotion_request_dict = create_a_new_promotion_request_instance.to_dict()
# create an instance of CreateANewPromotionRequest from a dict
create_a_new_promotion_request_from_dict = CreateANewPromotionRequest.from_dict(create_a_new_promotion_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


