# RegisterANewDomainRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | The domain to register (e.g., \&quot;casino.example.com\&quot;). | 
**allowed_widgets** | **List[str]** | optional List of allowed widget types. Default: [\&quot;jackpot\&quot;]. | [optional] 

## Example

```python
from iplaygames_api.models.register_a_new_domain_request import RegisterANewDomainRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RegisterANewDomainRequest from a JSON string
register_a_new_domain_request_instance = RegisterANewDomainRequest.from_json(json)
# print the JSON string representation of the object
print(RegisterANewDomainRequest.to_json())

# convert the object into a dict
register_a_new_domain_request_dict = register_a_new_domain_request_instance.to_dict()
# create an instance of RegisterANewDomainRequest from a dict
register_a_new_domain_request_from_dict = RegisterANewDomainRequest.from_dict(register_a_new_domain_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


