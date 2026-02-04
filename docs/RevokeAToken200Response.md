# RevokeAToken200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from iplaygames_api.models.revoke_a_token200_response import RevokeAToken200Response

# TODO update the JSON string below
json = "{}"
# create an instance of RevokeAToken200Response from a JSON string
revoke_a_token200_response_instance = RevokeAToken200Response.from_json(json)
# print the JSON string representation of the object
print(RevokeAToken200Response.to_json())

# convert the object into a dict
revoke_a_token200_response_dict = revoke_a_token200_response_instance.to_dict()
# create an instance of RevokeAToken200Response from a dict
revoke_a_token200_response_from_dict = RevokeAToken200Response.from_dict(revoke_a_token200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


