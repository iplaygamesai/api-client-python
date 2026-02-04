# GenerateAWidgetTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_token** | **str** | The domain token from domain registration. | 
**pool_types** | **List[str]** | optional Allowed jackpot pool types. Default: [\&quot;daily\&quot;,\&quot;weekly\&quot;,\&quot;monthly\&quot;]. | [optional] 
**player_id** | **str** | optional Lock token to specific player (anonymous mode if omitted). | [optional] 
**currency** | **str** | optional Player&#39;s currency (required if player_id provided). | [optional] 
**expires_at** | [**datetime**](Datetime.md) | optional Token expiration time (null &#x3D; never expires). | [optional] 
**configuration** | **object** | optional Additional widget configuration. | [optional] 

## Example

```python
from iplaygames_api.models.generate_a_widget_token_request import GenerateAWidgetTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GenerateAWidgetTokenRequest from a JSON string
generate_a_widget_token_request_instance = GenerateAWidgetTokenRequest.from_json(json)
# print the JSON string representation of the object
print(GenerateAWidgetTokenRequest.to_json())

# convert the object into a dict
generate_a_widget_token_request_dict = generate_a_widget_token_request_instance.to_dict()
# create an instance of GenerateAWidgetTokenRequest from a dict
generate_a_widget_token_request_from_dict = GenerateAWidgetTokenRequest.from_dict(generate_a_widget_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


