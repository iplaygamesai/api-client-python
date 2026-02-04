# CancelAStandaloneFreespin200ResponseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freespin_id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**cancelled_at** | **str** |  | [optional] 
**remaining_count** | **int** |  | [optional] 
**used_count** | **int** |  | [optional] 

## Example

```python
from iplaygames_api.models.cancel_a_standalone_freespin200_response_data import CancelAStandaloneFreespin200ResponseData

# TODO update the JSON string below
json = "{}"
# create an instance of CancelAStandaloneFreespin200ResponseData from a JSON string
cancel_a_standalone_freespin200_response_data_instance = CancelAStandaloneFreespin200ResponseData.from_json(json)
# print the JSON string representation of the object
print(CancelAStandaloneFreespin200ResponseData.to_json())

# convert the object into a dict
cancel_a_standalone_freespin200_response_data_dict = cancel_a_standalone_freespin200_response_data_instance.to_dict()
# create an instance of CancelAStandaloneFreespin200ResponseData from a dict
cancel_a_standalone_freespin200_response_data_from_dict = CancelAStandaloneFreespin200ResponseData.from_dict(cancel_a_standalone_freespin200_response_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


