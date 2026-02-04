# StartAMultiSession201ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**multi_session_id** | **str** |  | [optional] 
**swipe_url** | **str** |  | [optional] 
**total_games** | **int** |  | [optional] 
**games** | [**List[StartAMultiSession201ResponseDataGamesInner]**](StartAMultiSession201ResponseDataGamesInner.md) |  | [optional] 
**expires_at** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.start_a_multi_session201_response_data import StartAMultiSession201ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of StartAMultiSession201ResponseData from a JSON string
start_a_multi_session201_response_data_instance = StartAMultiSession201ResponseData.from_json(json)
# print the JSON string representation of the object
print(StartAMultiSession201ResponseData.to_json())

# convert the object into a dict
start_a_multi_session201_response_data_dict = start_a_multi_session201_response_data_instance.to_dict()
# create an instance of StartAMultiSession201ResponseData from a dict
start_a_multi_session201_response_data_from_dict = StartAMultiSession201ResponseData.from_dict(start_a_multi_session201_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


