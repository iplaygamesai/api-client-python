# StartAMultiSessionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**player_id** | **str** | Player&#39;s ID in your system. | 
**currency** | **str** | Three-letter currency code (ISO 4217). | 
**country_code** | **str** | Two-letter country code (ISO 3166-1 alpha-2). | 
**ip_address** | **str** | Player&#39;s IP address. | 
**game_ids** | **List[str]** | optional Specific game IDs to include. If not provided, picks random games from each available provider. | [optional] 
**locale** | **str** | optional Player&#39;s language preference (ISO 639-1). | [optional] 
**device** | **str** | optional Device type: desktop, mobile, tablet. | [optional] 

## Example

```python
from iplaygames_api.models.start_a_multi_session_request import StartAMultiSessionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StartAMultiSessionRequest from a JSON string
start_a_multi_session_request_instance = StartAMultiSessionRequest.from_json(json)
# print the JSON string representation of the object
print(StartAMultiSessionRequest.to_json())

# convert the object into a dict
start_a_multi_session_request_dict = start_a_multi_session_request_instance.to_dict()
# create an instance of StartAMultiSessionRequest from a dict
start_a_multi_session_request_from_dict = StartAMultiSessionRequest.from_dict(start_a_multi_session_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


