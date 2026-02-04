# iplaygames_api.GameSessionsApi

All URIs are relative to *https://api.iplaygames.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**end_a_game_session**](GameSessionsApi.md#end_a_game_session) | **POST** /api/v1/game-sessions/{session_id}/end | End a game session
[**get_session_status**](GameSessionsApi.md#get_session_status) | **GET** /api/v1/game-sessions/{session_id}/status | Get session status
[**start_a_game_session**](GameSessionsApi.md#start_a_game_session) | **POST** /api/v1/game-sessions/start | Start a game session


# **end_a_game_session**
> EndAGameSession200Response end_a_game_session(session_id)

End a game session

Terminate an active game session

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.end_a_game_session200_response import EndAGameSession200Response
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
    api_instance = iplaygames_api.GameSessionsApi(api_client)
    session_id = 'abc123' # str | The session ID to end.

    try:
        # End a game session
        api_response = api_instance.end_a_game_session(session_id)
        print("The response of GameSessionsApi->end_a_game_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GameSessionsApi->end_a_game_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**| The session ID to end. | 

### Return type

[**EndAGameSession200Response**](EndAGameSession200Response.md)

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

# **get_session_status**
> GetSessionStatus200Response get_session_status(session_id)

Get session status

Retrieve the current status of a game session

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.get_session_status200_response import GetSessionStatus200Response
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
    api_instance = iplaygames_api.GameSessionsApi(api_client)
    session_id = 'abc123' # str | The session ID.

    try:
        # Get session status
        api_response = api_instance.get_session_status(session_id)
        print("The response of GameSessionsApi->get_session_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GameSessionsApi->get_session_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | **str**| The session ID. | 

### Return type

[**GetSessionStatus200Response**](GetSessionStatus200Response.md)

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

# **start_a_game_session**
> StartAGameSession201Response start_a_game_session(start_a_game_session_request)

Start a game session

Initialize a new game session for a player

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.start_a_game_session201_response import StartAGameSession201Response
from iplaygames_api.models.start_a_game_session_request import StartAGameSessionRequest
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
    api_instance = iplaygames_api.GameSessionsApi(api_client)
    start_a_game_session_request = iplaygames_api.StartAGameSessionRequest() # StartAGameSessionRequest | 

    try:
        # Start a game session
        api_response = api_instance.start_a_game_session(start_a_game_session_request)
        print("The response of GameSessionsApi->start_a_game_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GameSessionsApi->start_a_game_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_a_game_session_request** | [**StartAGameSessionRequest**](StartAGameSessionRequest.md)|  | 

### Return type

[**StartAGameSession201Response**](StartAGameSession201Response.md)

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
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

