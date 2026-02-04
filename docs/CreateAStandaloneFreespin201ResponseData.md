# CreateAStandaloneFreespin201ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freespin_id** | **str** |  | [optional] 
**player_id** | **str** |  | [optional] 
**game_id** | **int** |  | [optional] 
**total_count** | **int** |  | [optional] 
**bet_amount** | **float** |  | [optional] 
**currency** | **str** |  | [optional] 
**expires_at** | **str** |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.create_a_standalone_freespin201_response_data import CreateAStandaloneFreespin201ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAStandaloneFreespin201ResponseData from a JSON string
create_a_standalone_freespin201_response_data_instance = CreateAStandaloneFreespin201ResponseData.from_json(json)
# print the JSON string representation of the object
print(CreateAStandaloneFreespin201ResponseData.to_json())

# convert the object into a dict
create_a_standalone_freespin201_response_data_dict = create_a_standalone_freespin201_response_data_instance.to_dict()
# create an instance of CreateAStandaloneFreespin201ResponseData from a dict
create_a_standalone_freespin201_response_data_from_dict = CreateAStandaloneFreespin201ResponseData.from_dict(create_a_standalone_freespin201_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


