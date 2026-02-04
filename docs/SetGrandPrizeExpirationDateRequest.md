# SetGrandPrizeExpirationDateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires_at** | **str** | Must be a valid date. Must be a date after &lt;code&gt;now&lt;/code&gt;. | 

## Example

```python
from iplaygames_api.models.set_grand_prize_expiration_date_request import SetGrandPrizeExpirationDateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetGrandPrizeExpirationDateRequest from a JSON string
set_grand_prize_expiration_date_request_instance = SetGrandPrizeExpirationDateRequest.from_json(json)
# print the JSON string representation of the object
print(SetGrandPrizeExpirationDateRequest.to_json())

# convert the object into a dict
set_grand_prize_expiration_date_request_dict = set_grand_prize_expiration_date_request_instance.to_dict()
# create an instance of SetGrandPrizeExpirationDateRequest from a dict
set_grand_prize_expiration_date_request_from_dict = SetGrandPrizeExpirationDateRequest.from_dict(set_grand_prize_expiration_date_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


