# GetSessionStatus200ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**session_id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**player_id** | **str** |  | [optional] 
**game** | [**GetSessionStatus200ResponseDataGame**](GetSessionStatus200ResponseDataGame.md) |  | [optional] 
**started_at** | **str** |  | [optional] 
**last_activity** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.get_session_status200_response_data import GetSessionStatus200ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of GetSessionStatus200ResponseData from a JSON string
get_session_status200_response_data_instance = GetSessionStatus200ResponseData.from_json(json)
# print the JSON string representation of the object
print(GetSessionStatus200ResponseData.to_json())

# convert the object into a dict
get_session_status200_response_data_dict = get_session_status200_response_data_instance.to_dict()
# create an instance of GetSessionStatus200ResponseData from a dict
get_session_status200_response_data_from_dict = GetSessionStatus200ResponseData.from_dict(get_session_status200_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


