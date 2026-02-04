# iplaygames_api.GameTransactionsApi

All URIs are relative to *https://api.iplaygames.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_transaction_details**](GameTransactionsApi.md#get_transaction_details) | **GET** /api/v1/game-transactions/{id} | Get transaction details
[**get_transaction_history**](GameTransactionsApi.md#get_transaction_history) | **GET** /api/v1/game-transactions | Get transaction history


# **get_transaction_details**
> str get_transaction_details(id)

Get transaction details

Retrieve detailed information about a specific transaction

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
    api_instance = iplaygames_api.GameTransactionsApi(api_client)
    id = 789 # int | The ID of the transaction.

    try:
        # Get transaction details
        api_response = api_instance.get_transaction_details(id)
        print("The response of GameTransactionsApi->get_transaction_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GameTransactionsApi->get_transaction_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The ID of the transaction. | 

### Return type

**str**

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**404** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_transaction_history**
> GetTransactionHistory200Response get_transaction_history(player_id=player_id, game_id=game_id, type=type, from_date=from_date, to_date=to_date, limit=limit, offset=offset)

Get transaction history

Retrieve a list of game transactions for the authenticated operator

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.get_transaction_history200_response import GetTransactionHistory200Response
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
    api_instance = iplaygames_api.GameTransactionsApi(api_client)
    player_id = 'player_456' # str | Filter by player ID. (optional)
    game_id = 123 # int | Filter by game ID. (optional)
    type = 'bet' # str | Filter by transaction type (bet, win, rollback). (optional)
    from_date = '2024-01-01T00:00:00Z' # str | Filter transactions from date (ISO 8601). (optional)
    to_date = '2024-01-31T23:59:59Z' # str | Filter transactions to date (ISO 8601). (optional)
    limit = 50 # int | Number of results per page. Default: 100. (optional)
    offset = 100 # int | Number of results to skip. Default: 0. (optional)

    try:
        # Get transaction history
        api_response = api_instance.get_transaction_history(player_id=player_id, game_id=game_id, type=type, from_date=from_date, to_date=to_date, limit=limit, offset=offset)
        print("The response of GameTransactionsApi->get_transaction_history:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GameTransactionsApi->get_transaction_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **player_id** | **str**| Filter by player ID. | [optional] 
 **game_id** | **int**| Filter by game ID. | [optional] 
 **type** | **str**| Filter by transaction type (bet, win, rollback). | [optional] 
 **from_date** | **str**| Filter transactions from date (ISO 8601). | [optional] 
 **to_date** | **str**| Filter transactions to date (ISO 8601). | [optional] 
 **limit** | **int**| Number of results per page. Default: 100. | [optional] 
 **offset** | **int**| Number of results to skip. Default: 0. | [optional] 

### Return type

[**GetTransactionHistory200Response**](GetTransactionHistory200Response.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

