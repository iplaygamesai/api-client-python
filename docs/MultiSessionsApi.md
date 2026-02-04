# iplaygames_api.MultiSessionsApi

All URIs are relative to *https://api.iplaygames.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**end_multi_session**](MultiSessionsApi.md#end_multi_session) | **POST** /api/v1/multi-sessions/{token}/end | End multi-session
[**get_multi_session_status**](MultiSessionsApi.md#get_multi_session_status) | **GET** /api/v1/multi-sessions/{token}/status | Get multi-session status
[**start_a_multi_session**](MultiSessionsApi.md#start_a_multi_session) | **POST** /api/v1/multi-sessions/start | Start a multi-session


# **end_multi_session**
> EndMultiSession200Response end_multi_session(token)

End multi-session

Close all active game sessions in a multi-session.

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.end_multi_session200_response import EndMultiSession200Response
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
    api_instance = iplaygames_api.MultiSessionsApi(api_client)
    token = '550e8400-e29b-41d4-a716-446655440000' # str | The multi-session token.

    try:
        # End multi-session
        api_response = api_instance.end_multi_session(token)
        print("The response of MultiSessionsApi->end_multi_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MultiSessionsApi->end_multi_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| The multi-session token. | 

### Return type

[**EndMultiSession200Response**](EndMultiSession200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**401** |  |  -  |
**404** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_multi_session_status**
> GetMultiSessionStatus200Response get_multi_session_status(token)

Get multi-session status

Retrieve the current status and game list for a multi-session.

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.get_multi_session_status200_response import GetMultiSessionStatus200Response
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
    api_instance = iplaygames_api.MultiSessionsApi(api_client)
    token = '550e8400-e29b-41d4-a716-446655440000' # str | The multi-session token.

    try:
        # Get multi-session status
        api_response = api_instance.get_multi_session_status(token)
        print("The response of MultiSessionsApi->get_multi_session_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MultiSessionsApi->get_multi_session_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| The multi-session token. | 

### Return type

[**GetMultiSessionStatus200Response**](GetMultiSessionStatus200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**404** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_a_multi_session**
> StartAMultiSession201Response start_a_multi_session(start_a_multi_session_request)

Start a multi-session

Create multiple game sessions at once for a swipeable interface.
Returns a URL that can be loaded in the player's browser for a TikTok-style
game discovery experience.

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.start_a_multi_session201_response import StartAMultiSession201Response
from iplaygames_api.models.start_a_multi_session_request import StartAMultiSessionRequest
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
    api_instance = iplaygames_api.MultiSessionsApi(api_client)
    start_a_multi_session_request = iplaygames_api.StartAMultiSessionRequest() # StartAMultiSessionRequest | 

    try:
        # Start a multi-session
        api_response = api_instance.start_a_multi_session(start_a_multi_session_request)
        print("The response of MultiSessionsApi->start_a_multi_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MultiSessionsApi->start_a_multi_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_a_multi_session_request** | [**StartAMultiSessionRequest**](StartAMultiSessionRequest.md)|  | 

### Return type

[**StartAMultiSession201Response**](StartAMultiSession201Response.md)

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
**401** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

