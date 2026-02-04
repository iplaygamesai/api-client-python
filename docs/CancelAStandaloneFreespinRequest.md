# CancelAStandaloneFreespinRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | optional Reason for cancellation. | [optional] 

## Example

```python
from iplaygames_api.models.cancel_a_standalone_freespin_request import CancelAStandaloneFreespinRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CancelAStandaloneFreespinRequest from a JSON string
cancel_a_standalone_freespin_request_instance = CancelAStandaloneFreespinRequest.from_json(json)
# print the JSON string representation of the object
print(CancelAStandaloneFreespinRequest.to_json())

# convert the object into a dict
cancel_a_standalone_freespin_request_dict = cancel_a_standalone_freespin_request_instance.to_dict()
# create an instance of CancelAStandaloneFreespinRequest from a dict
cancel_a_standalone_freespin_request_from_dict = CancelAStandaloneFreespinRequest.from_dict(cancel_a_standalone_freespin_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


