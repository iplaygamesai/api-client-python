# iplaygames_api.FreespinsApi

All URIs are relative to *https://api.iplaygames.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_a_standalone_freespin**](FreespinsApi.md#cancel_a_standalone_freespin) | **POST** /api/v1/freespins/{freespin_id}/cancel | Cancel a standalone freespin
[**create_a_standalone_freespin**](FreespinsApi.md#create_a_standalone_freespin) | **POST** /api/v1/freespins | Create a standalone freespin


# **cancel_a_standalone_freespin**
> CancelAStandaloneFreespin200Response cancel_a_standalone_freespin(freespin_id, cancel_a_standalone_freespin_request=cancel_a_standalone_freespin_request)

Cancel a standalone freespin

Cancel an existing freespin for a player. This will attempt to cancel the
freespin at the provider level (if supported) and mark it as cancelled in
our system.

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.cancel_a_standalone_freespin200_response import CancelAStandaloneFreespin200Response
from iplaygames_api.models.cancel_a_standalone_freespin_request import CancelAStandaloneFreespinRequest
from iplaygames_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.iplaygames.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = iplaygames_api.Configuration(
    host = "https://api.iplaygames.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: default
configuration = iplaygames_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with iplaygames_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = iplaygames_api.FreespinsApi(api_client)
    freespin_id = 'campaign_abc' # str | The freespin campaign ID.
    cancel_a_standalone_freespin_request = iplaygames_api.CancelAStandaloneFreespinRequest() # CancelAStandaloneFreespinRequest |  (optional)

    try:
        # Cancel a standalone freespin
        api_response = api_instance.cancel_a_standalone_freespin(freespin_id, cancel_a_standalone_freespin_request=cancel_a_standalone_freespin_request)
        print("The response of FreespinsApi->cancel_a_standalone_freespin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FreespinsApi->cancel_a_standalone_freespin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **freespin_id** | **str**| The freespin campaign ID. | 
 **cancel_a_standalone_freespin_request** | [**CancelAStandaloneFreespinRequest**](CancelAStandaloneFreespinRequest.md)|  | [optional] 

### Return type

[**CancelAStandaloneFreespin200Response**](CancelAStandaloneFreespin200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**401** |  |  -  |
**404** |  |  -  |
**409** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_a_standalone_freespin**
> CreateAStandaloneFreespin201Response create_a_standalone_freespin(create_a_standalone_freespin_request)

Create a standalone freespin

Issue free spins to a player for a specific game without starting a game session.
The player can use these freespins when they next start a game session.

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.create_a_standalone_freespin201_response import CreateAStandaloneFreespin201Response
from iplaygames_api.models.create_a_standalone_freespin_request import CreateAStandaloneFreespinRequest
from iplaygames_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.iplaygames.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = iplaygames_api.Configuration(
    host = "https://api.iplaygames.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: default
configuration = iplaygames_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with iplaygames_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = iplaygames_api.FreespinsApi(api_client)
    create_a_standalone_freespin_request = iplaygames_api.CreateAStandaloneFreespinRequest() # CreateAStandaloneFreespinRequest | 

    try:
        # Create a standalone freespin
        api_response = api_instance.create_a_standalone_freespin(create_a_standalone_freespin_request)
        print("The response of FreespinsApi->create_a_standalone_freespin:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FreespinsApi->create_a_standalone_freespin: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_a_standalone_freespin_request** | [**CreateAStandaloneFreespinRequest**](CreateAStandaloneFreespinRequest.md)|  | 

### Return type

[**CreateAStandaloneFreespin201Response**](CreateAStandaloneFreespin201Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** |  |  -  |
**403** |  |  -  |
**404** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

