# iplaygames_api.GamesApi

All URIs are relative to *https://api.iplaygames.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_api_v1_games_id**](GamesApi.md#get_api_v1_games_id) | **GET** /api/v1/games/{id} | 
[**list_games**](GamesApi.md#list_games) | **GET** /api/v1/games | List games


# **get_api_v1_games_id**
> get_api_v1_games_id(id)





### Example

* Bearer Authentication (default):

```python
import iplaygames_api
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
    api_instance = iplaygames_api.GamesApi(api_client)
    id = 'architecto' # str | The ID of the game.

    try:
        # 
        api_instance.get_api_v1_games_id(id)
    except Exception as e:
        print("Exception when calling GamesApi->get_api_v1_games_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the game. | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**401** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_games**
> ListGames200Response list_games(search=search, producer_id=producer_id, provider=provider, type=type, per_page=per_page, list_games_request=list_games_request)

List games

Get a list of available games for the operator

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.list_games200_response import ListGames200Response
from iplaygames_api.models.list_games_request import ListGamesRequest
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
    api_instance = iplaygames_api.GamesApi(api_client)
    search = 'sweet bonanza' # str | Search games by name. (optional)
    producer_id = 1 # int | Filter by producer ID. (optional)
    provider = 'nuxgaming' # str | Filter by provider slug. (optional)
    type = 'slot' # str | Filter by game type. (optional)
    per_page = '20' # str | Number of results per page or \"all\" for all results. (optional)
    list_games_request = iplaygames_api.ListGamesRequest() # ListGamesRequest |  (optional)

    try:
        # List games
        api_response = api_instance.list_games(search=search, producer_id=producer_id, provider=provider, type=type, per_page=per_page, list_games_request=list_games_request)
        print("The response of GamesApi->list_games:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GamesApi->list_games: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **str**| Search games by name. | [optional] 
 **producer_id** | **int**| Filter by producer ID. | [optional] 
 **provider** | **str**| Filter by provider slug. | [optional] 
 **type** | **str**| Filter by game type. | [optional] 
 **per_page** | **str**| Number of results per page or \&quot;all\&quot; for all results. | [optional] 
 **list_games_request** | [**ListGamesRequest**](ListGamesRequest.md)|  | [optional] 

### Return type

[**ListGames200Response**](ListGames200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

