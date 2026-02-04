# iplaygames_api.EndpointsApi

All URIs are relative to *https://api.iplaygames.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_a_contribution_to_a_jackpot_pool**](EndpointsApi.md#add_a_contribution_to_a_jackpot_pool) | **POST** /api/v1/jackpot/contribute | Add a contribution to a jackpot pool
[**add_games_to_a_jackpot_pool_type**](EndpointsApi.md#add_games_to_a_jackpot_pool_type) | **POST** /api/v1/jackpot/games | Add games to a jackpot pool type
[**bulk_create_external_games_from_json_array**](EndpointsApi.md#bulk_create_external_games_from_json_array) | **POST** /api/v1/external-games/bulk | Bulk create external games from JSON array
[**bulk_delete_external_games_by_ids**](EndpointsApi.md#bulk_delete_external_games_by_ids) | **DELETE** /api/v1/external-games/bulk | Bulk delete external games by IDs
[**configure_jackpot_settings_for_the_operator**](EndpointsApi.md#configure_jackpot_settings_for_the_operator) | **POST** /api/v1/jackpot/configure | Configure jackpot settings for the operator
[**configure_live_mode_settings_for_a_pool**](EndpointsApi.md#configure_live_mode_settings_for_a_pool) | **PUT** /api/v1/jackpot/pools/{poolId}/live-mode | Configure live mode settings for a pool
[**create_a_new_promotion**](EndpointsApi.md#create_a_new_promotion) | **POST** /api/v1/promotions | Create a new promotion
[**create_a_single_external_game**](EndpointsApi.md#create_a_single_external_game) | **POST** /api/v1/external-games | Create a single external game
[**create_a_targeted_player_configuration**](EndpointsApi.md#create_a_targeted_player_configuration) | **POST** /api/v1/jackpot/targeted-players | Create a targeted player configuration
[**deactivate_a_targeted_player_configuration**](EndpointsApi.md#deactivate_a_targeted_player_configuration) | **DELETE** /api/v1/jackpot/targeted-players/{targetedPlayerId} | Deactivate a targeted player configuration
[**delete_a_promotion**](EndpointsApi.md#delete_a_promotion) | **DELETE** /api/v1/promotions/{id} | Delete a promotion
[**delete_an_external_game**](EndpointsApi.md#delete_an_external_game) | **DELETE** /api/v1/external-games/{id} | Delete an external game
[**get_a_single_external_game**](EndpointsApi.md#get_a_single_external_game) | **GET** /api/v1/external-games/{id} | Get a single external game
[**get_a_specific_promotion**](EndpointsApi.md#get_a_specific_promotion) | **GET** /api/v1/promotions/{id} | Get a specific promotion
[**get_api_v1_producers**](EndpointsApi.md#get_api_v1_producers) | **GET** /api/v1/producers | 
[**get_api_v1_producers_id**](EndpointsApi.md#get_api_v1_producers_id) | **GET** /api/v1/producers/{id} | 
[**get_api_v1_transaction_exports_export_id_download**](EndpointsApi.md#get_api_v1_transaction_exports_export_id_download) | **GET** /api/v1/transaction-exports/{export_id}/download | 
[**get_current_configuration_with_games**](EndpointsApi.md#get_current_configuration_with_games) | **GET** /api/v1/jackpot/configuration | Get current configuration with games
[**get_games_for_a_pool_type_or_all_pool_types**](EndpointsApi.md#get_games_for_a_pool_type_or_all_pool_types) | **GET** /api/v1/jackpot/games | Get games for a pool type or all pool types
[**get_leaderboard_for_a_promotion**](EndpointsApi.md#get_leaderboard_for_a_promotion) | **GET** /api/v1/promotions/{id}/leaderboard | Get leaderboard for a promotion
[**get_player_contribution_history**](EndpointsApi.md#get_player_contribution_history) | **GET** /api/v1/jackpot/contributions | Get player contribution history
[**get_pool_details**](EndpointsApi.md#get_pool_details) | **GET** /api/v1/jackpot/pools/{poolId} | Get pool details
[**get_pool_winners**](EndpointsApi.md#get_pool_winners) | **GET** /api/v1/jackpot/pools/{poolId}/winners | Get pool winners
[**get_targeted_player_details**](EndpointsApi.md#get_targeted_player_details) | **GET** /api/v1/jackpot/targeted-players/{targetedPlayerId} | Get targeted player details
[**get_unique_producer_names_for_filtering**](EndpointsApi.md#get_unique_producer_names_for_filtering) | **GET** /api/v1/external-games/producers | Get unique producer names for filtering
[**get_winners_for_a_promotion**](EndpointsApi.md#get_winners_for_a_promotion) | **GET** /api/v1/promotions/{id}/winners | Get winners for a promotion
[**import_external_games_from_csv_file**](EndpointsApi.md#import_external_games_from_csv_file) | **POST** /api/v1/external-games/import/csv | Import external games from CSV file
[**import_external_games_from_json_paste**](EndpointsApi.md#import_external_games_from_json_paste) | **POST** /api/v1/external-games/import/json | Import external games from JSON paste
[**list_external_games_for_operator**](EndpointsApi.md#list_external_games_for_operator) | **GET** /api/v1/external-games | List external games for operator
[**list_operators_jackpot_pools**](EndpointsApi.md#list_operators_jackpot_pools) | **GET** /api/v1/jackpot/pools | List operator&#39;s jackpot pools
[**list_promotions_for_the_operator**](EndpointsApi.md#list_promotions_for_the_operator) | **GET** /api/v1/promotions | List promotions for the operator
[**list_targeted_players_for_operator**](EndpointsApi.md#list_targeted_players_for_operator) | **GET** /api/v1/jackpot/targeted-players | List targeted players for operator
[**manage_games_for_a_promotion**](EndpointsApi.md#manage_games_for_a_promotion) | **POST** /api/v1/promotions/{id}/games | Manage games for a promotion
[**manually_distribute_prizes_for_a_period**](EndpointsApi.md#manually_distribute_prizes_for_a_period) | **POST** /api/v1/promotions/{id}/periods/{periodId}/distribute | Manually distribute prizes for a period
[**manually_trigger_pool_release**](EndpointsApi.md#manually_trigger_pool_release) | **POST** /api/v1/jackpot/pools/{poolId}/release | Manually trigger pool release
[**opt_in_operator_to_a_platformnetwork_promotion**](EndpointsApi.md#opt_in_operator_to_a_platformnetwork_promotion) | **POST** /api/v1/promotions/{id}/opt-in | Opt-in operator to a platform/network promotion
[**opt_out_operator_from_a_platformnetwork_promotion**](EndpointsApi.md#opt_out_operator_from_a_platformnetwork_promotion) | **POST** /api/v1/promotions/{id}/opt-out | Opt-out operator from a platform/network promotion
[**post_api_v1_game_transactions_export**](EndpointsApi.md#post_api_v1_game_transactions_export) | **POST** /api/v1/game-transactions/export | 
[**remove_games_from_a_jackpot_pool_type**](EndpointsApi.md#remove_games_from_a_jackpot_pool_type) | **DELETE** /api/v1/jackpot/games | Remove games from a jackpot pool type
[**set_grand_prize_expiration_date**](EndpointsApi.md#set_grand_prize_expiration_date) | **PUT** /api/v1/jackpot/pools/{poolId}/expiration | Set grand prize expiration date
[**update_a_promotion**](EndpointsApi.md#update_a_promotion) | **PUT** /api/v1/promotions/{id} | Update a promotion
[**update_an_external_game**](EndpointsApi.md#update_an_external_game) | **PUT** /api/v1/external-games/{id} | Update an external game


# **add_a_contribution_to_a_jackpot_pool**
> add_a_contribution_to_a_jackpot_pool(add_a_contribution_to_a_jackpot_pool_request)

Add a contribution to a jackpot pool



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.add_a_contribution_to_a_jackpot_pool_request import AddAContributionToAJackpotPoolRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    add_a_contribution_to_a_jackpot_pool_request = iplaygames_api.AddAContributionToAJackpotPoolRequest() # AddAContributionToAJackpotPoolRequest | 

    try:
        # Add a contribution to a jackpot pool
        api_instance.add_a_contribution_to_a_jackpot_pool(add_a_contribution_to_a_jackpot_pool_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->add_a_contribution_to_a_jackpot_pool: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **add_a_contribution_to_a_jackpot_pool_request** | [**AddAContributionToAJackpotPoolRequest**](AddAContributionToAJackpotPoolRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_games_to_a_jackpot_pool_type**
> add_games_to_a_jackpot_pool_type(add_games_to_a_jackpot_pool_type_request)

Add games to a jackpot pool type



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.add_games_to_a_jackpot_pool_type_request import AddGamesToAJackpotPoolTypeRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    add_games_to_a_jackpot_pool_type_request = iplaygames_api.AddGamesToAJackpotPoolTypeRequest() # AddGamesToAJackpotPoolTypeRequest | 

    try:
        # Add games to a jackpot pool type
        api_instance.add_games_to_a_jackpot_pool_type(add_games_to_a_jackpot_pool_type_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->add_games_to_a_jackpot_pool_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **add_games_to_a_jackpot_pool_type_request** | [**AddGamesToAJackpotPoolTypeRequest**](AddGamesToAJackpotPoolTypeRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_create_external_games_from_json_array**
> bulk_create_external_games_from_json_array(bulk_create_external_games_from_json_array_request)

Bulk create external games from JSON array



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.bulk_create_external_games_from_json_array_request import BulkCreateExternalGamesFromJSONArrayRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    bulk_create_external_games_from_json_array_request = iplaygames_api.BulkCreateExternalGamesFromJSONArrayRequest() # BulkCreateExternalGamesFromJSONArrayRequest | 

    try:
        # Bulk create external games from JSON array
        api_instance.bulk_create_external_games_from_json_array(bulk_create_external_games_from_json_array_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->bulk_create_external_games_from_json_array: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_create_external_games_from_json_array_request** | [**BulkCreateExternalGamesFromJSONArrayRequest**](BulkCreateExternalGamesFromJSONArrayRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulk_delete_external_games_by_ids**
> bulk_delete_external_games_by_ids(bulk_delete_external_games_by_ids_request=bulk_delete_external_games_by_ids_request)

Bulk delete external games by IDs



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.bulk_delete_external_games_by_ids_request import BulkDeleteExternalGamesByIDsRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    bulk_delete_external_games_by_ids_request = iplaygames_api.BulkDeleteExternalGamesByIDsRequest() # BulkDeleteExternalGamesByIDsRequest |  (optional)

    try:
        # Bulk delete external games by IDs
        api_instance.bulk_delete_external_games_by_ids(bulk_delete_external_games_by_ids_request=bulk_delete_external_games_by_ids_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->bulk_delete_external_games_by_ids: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_delete_external_games_by_ids_request** | [**BulkDeleteExternalGamesByIDsRequest**](BulkDeleteExternalGamesByIDsRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **configure_jackpot_settings_for_the_operator**
> configure_jackpot_settings_for_the_operator(configure_jackpot_settings_for_the_operator_request=configure_jackpot_settings_for_the_operator_request)

Configure jackpot settings for the operator



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.configure_jackpot_settings_for_the_operator_request import ConfigureJackpotSettingsForTheOperatorRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    configure_jackpot_settings_for_the_operator_request = iplaygames_api.ConfigureJackpotSettingsForTheOperatorRequest() # ConfigureJackpotSettingsForTheOperatorRequest |  (optional)

    try:
        # Configure jackpot settings for the operator
        api_instance.configure_jackpot_settings_for_the_operator(configure_jackpot_settings_for_the_operator_request=configure_jackpot_settings_for_the_operator_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->configure_jackpot_settings_for_the_operator: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **configure_jackpot_settings_for_the_operator_request** | [**ConfigureJackpotSettingsForTheOperatorRequest**](ConfigureJackpotSettingsForTheOperatorRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **configure_live_mode_settings_for_a_pool**
> configure_live_mode_settings_for_a_pool(pool_id, configure_live_mode_settings_for_a_pool_request)

Configure live mode settings for a pool



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.configure_live_mode_settings_for_a_pool_request import ConfigureLiveModeSettingsForAPoolRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    pool_id = 'architecto' # str | 
    configure_live_mode_settings_for_a_pool_request = iplaygames_api.ConfigureLiveModeSettingsForAPoolRequest() # ConfigureLiveModeSettingsForAPoolRequest | 

    try:
        # Configure live mode settings for a pool
        api_instance.configure_live_mode_settings_for_a_pool(pool_id, configure_live_mode_settings_for_a_pool_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->configure_live_mode_settings_for_a_pool: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | **str**|  | 
 **configure_live_mode_settings_for_a_pool_request** | [**ConfigureLiveModeSettingsForAPoolRequest**](ConfigureLiveModeSettingsForAPoolRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_a_new_promotion**
> create_a_new_promotion(create_a_new_promotion_request)

Create a new promotion



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.create_a_new_promotion_request import CreateANewPromotionRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    create_a_new_promotion_request = iplaygames_api.CreateANewPromotionRequest() # CreateANewPromotionRequest | 

    try:
        # Create a new promotion
        api_instance.create_a_new_promotion(create_a_new_promotion_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->create_a_new_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_a_new_promotion_request** | [**CreateANewPromotionRequest**](CreateANewPromotionRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_a_single_external_game**
> create_a_single_external_game(create_a_single_external_game_request)

Create a single external game



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.create_a_single_external_game_request import CreateASingleExternalGameRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    create_a_single_external_game_request = iplaygames_api.CreateASingleExternalGameRequest() # CreateASingleExternalGameRequest | 

    try:
        # Create a single external game
        api_instance.create_a_single_external_game(create_a_single_external_game_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->create_a_single_external_game: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_a_single_external_game_request** | [**CreateASingleExternalGameRequest**](CreateASingleExternalGameRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_a_targeted_player_configuration**
> create_a_targeted_player_configuration(create_a_targeted_player_configuration_request)

Create a targeted player configuration



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.create_a_targeted_player_configuration_request import CreateATargetedPlayerConfigurationRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    create_a_targeted_player_configuration_request = iplaygames_api.CreateATargetedPlayerConfigurationRequest() # CreateATargetedPlayerConfigurationRequest | 

    try:
        # Create a targeted player configuration
        api_instance.create_a_targeted_player_configuration(create_a_targeted_player_configuration_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->create_a_targeted_player_configuration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_a_targeted_player_configuration_request** | [**CreateATargetedPlayerConfigurationRequest**](CreateATargetedPlayerConfigurationRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deactivate_a_targeted_player_configuration**
> deactivate_a_targeted_player_configuration(targeted_player_id)

Deactivate a targeted player configuration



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    targeted_player_id = 'architecto' # str | 

    try:
        # Deactivate a targeted player configuration
        api_instance.deactivate_a_targeted_player_configuration(targeted_player_id)
    except Exception as e:
        print("Exception when calling EndpointsApi->deactivate_a_targeted_player_configuration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **targeted_player_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_a_promotion**
> delete_a_promotion(id)

Delete a promotion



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.

    try:
        # Delete a promotion
        api_instance.delete_a_promotion(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->delete_a_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_an_external_game**
> delete_an_external_game(id)

Delete an external game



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the external game.

    try:
        # Delete an external game
        api_instance.delete_an_external_game(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->delete_an_external_game: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the external game. | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_a_single_external_game**
> get_a_single_external_game(id)

Get a single external game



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the external game.

    try:
        # Get a single external game
        api_instance.get_a_single_external_game(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_a_single_external_game: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the external game. | 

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

# **get_a_specific_promotion**
> get_a_specific_promotion(id)

Get a specific promotion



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.

    try:
        # Get a specific promotion
        api_instance.get_a_specific_promotion(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_a_specific_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 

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

# **get_api_v1_producers**
> get_api_v1_producers()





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
    api_instance = iplaygames_api.EndpointsApi(api_client)

    try:
        # 
        api_instance.get_api_v1_producers()
    except Exception as e:
        print("Exception when calling EndpointsApi->get_api_v1_producers: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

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

# **get_api_v1_producers_id**
> get_api_v1_producers_id(id)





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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the producer.

    try:
        # 
        api_instance.get_api_v1_producers_id(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_api_v1_producers_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the producer. | 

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

# **get_api_v1_transaction_exports_export_id_download**
> get_api_v1_transaction_exports_export_id_download(export_id)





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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    export_id = 16 # int | The ID of the export.

    try:
        # 
        api_instance.get_api_v1_transaction_exports_export_id_download(export_id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_api_v1_transaction_exports_export_id_download: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **export_id** | **int**| The ID of the export. | 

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
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_current_configuration_with_games**
> get_current_configuration_with_games()

Get current configuration with games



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
    api_instance = iplaygames_api.EndpointsApi(api_client)

    try:
        # Get current configuration with games
        api_instance.get_current_configuration_with_games()
    except Exception as e:
        print("Exception when calling EndpointsApi->get_current_configuration_with_games: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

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

# **get_games_for_a_pool_type_or_all_pool_types**
> get_games_for_a_pool_type_or_all_pool_types(get_games_for_a_pool_type_or_all_pool_types_request=get_games_for_a_pool_type_or_all_pool_types_request)

Get games for a pool type or all pool types



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.get_games_for_a_pool_type_or_all_pool_types_request import GetGamesForAPoolTypeOrAllPoolTypesRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    get_games_for_a_pool_type_or_all_pool_types_request = iplaygames_api.GetGamesForAPoolTypeOrAllPoolTypesRequest() # GetGamesForAPoolTypeOrAllPoolTypesRequest |  (optional)

    try:
        # Get games for a pool type or all pool types
        api_instance.get_games_for_a_pool_type_or_all_pool_types(get_games_for_a_pool_type_or_all_pool_types_request=get_games_for_a_pool_type_or_all_pool_types_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_games_for_a_pool_type_or_all_pool_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_games_for_a_pool_type_or_all_pool_types_request** | [**GetGamesForAPoolTypeOrAllPoolTypesRequest**](GetGamesForAPoolTypeOrAllPoolTypesRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**401** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_leaderboard_for_a_promotion**
> get_leaderboard_for_a_promotion(id)

Get leaderboard for a promotion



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.

    try:
        # Get leaderboard for a promotion
        api_instance.get_leaderboard_for_a_promotion(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_leaderboard_for_a_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 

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

# **get_player_contribution_history**
> get_player_contribution_history(get_player_contribution_history_request)

Get player contribution history



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.get_player_contribution_history_request import GetPlayerContributionHistoryRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    get_player_contribution_history_request = iplaygames_api.GetPlayerContributionHistoryRequest() # GetPlayerContributionHistoryRequest | 

    try:
        # Get player contribution history
        api_instance.get_player_contribution_history(get_player_contribution_history_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_player_contribution_history: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_player_contribution_history_request** | [**GetPlayerContributionHistoryRequest**](GetPlayerContributionHistoryRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**401** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_pool_details**
> get_pool_details(pool_id)

Get pool details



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    pool_id = 'architecto' # str | 

    try:
        # Get pool details
        api_instance.get_pool_details(pool_id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_pool_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | **str**|  | 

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

# **get_pool_winners**
> get_pool_winners(pool_id)

Get pool winners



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    pool_id = 'architecto' # str | 

    try:
        # Get pool winners
        api_instance.get_pool_winners(pool_id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_pool_winners: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | **str**|  | 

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

# **get_targeted_player_details**
> get_targeted_player_details(targeted_player_id)

Get targeted player details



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    targeted_player_id = 'architecto' # str | 

    try:
        # Get targeted player details
        api_instance.get_targeted_player_details(targeted_player_id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_targeted_player_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **targeted_player_id** | **str**|  | 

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

# **get_unique_producer_names_for_filtering**
> get_unique_producer_names_for_filtering()

Get unique producer names for filtering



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
    api_instance = iplaygames_api.EndpointsApi(api_client)

    try:
        # Get unique producer names for filtering
        api_instance.get_unique_producer_names_for_filtering()
    except Exception as e:
        print("Exception when calling EndpointsApi->get_unique_producer_names_for_filtering: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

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

# **get_winners_for_a_promotion**
> get_winners_for_a_promotion(id)

Get winners for a promotion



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.

    try:
        # Get winners for a promotion
        api_instance.get_winners_for_a_promotion(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->get_winners_for_a_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 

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

# **import_external_games_from_csv_file**
> import_external_games_from_csv_file(file)

Import external games from CSV file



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    file = None # bytearray | Must be a file. Must not be greater than 10240 kilobytes.

    try:
        # Import external games from CSV file
        api_instance.import_external_games_from_csv_file(file)
    except Exception as e:
        print("Exception when calling EndpointsApi->import_external_games_from_csv_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | **bytearray**| Must be a file. Must not be greater than 10240 kilobytes. | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_external_games_from_json_paste**
> import_external_games_from_json_paste(import_external_games_from_json_paste_request)

Import external games from JSON paste



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.import_external_games_from_json_paste_request import ImportExternalGamesFromJSONPasteRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    import_external_games_from_json_paste_request = iplaygames_api.ImportExternalGamesFromJSONPasteRequest() # ImportExternalGamesFromJSONPasteRequest | 

    try:
        # Import external games from JSON paste
        api_instance.import_external_games_from_json_paste(import_external_games_from_json_paste_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->import_external_games_from_json_paste: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **import_external_games_from_json_paste_request** | [**ImportExternalGamesFromJSONPasteRequest**](ImportExternalGamesFromJSONPasteRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_external_games_for_operator**
> list_external_games_for_operator(list_external_games_for_operator_request=list_external_games_for_operator_request)

List external games for operator



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.list_external_games_for_operator_request import ListExternalGamesForOperatorRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    list_external_games_for_operator_request = iplaygames_api.ListExternalGamesForOperatorRequest() # ListExternalGamesForOperatorRequest |  (optional)

    try:
        # List external games for operator
        api_instance.list_external_games_for_operator(list_external_games_for_operator_request=list_external_games_for_operator_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->list_external_games_for_operator: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_external_games_for_operator_request** | [**ListExternalGamesForOperatorRequest**](ListExternalGamesForOperatorRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**401** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_operators_jackpot_pools**
> list_operators_jackpot_pools(list_operators_jackpot_pools_request=list_operators_jackpot_pools_request)

List operator's jackpot pools



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.list_operators_jackpot_pools_request import ListOperatorsJackpotPoolsRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    list_operators_jackpot_pools_request = iplaygames_api.ListOperatorsJackpotPoolsRequest() # ListOperatorsJackpotPoolsRequest |  (optional)

    try:
        # List operator's jackpot pools
        api_instance.list_operators_jackpot_pools(list_operators_jackpot_pools_request=list_operators_jackpot_pools_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->list_operators_jackpot_pools: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_operators_jackpot_pools_request** | [**ListOperatorsJackpotPoolsRequest**](ListOperatorsJackpotPoolsRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**401** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_promotions_for_the_operator**
> list_promotions_for_the_operator()

List promotions for the operator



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
    api_instance = iplaygames_api.EndpointsApi(api_client)

    try:
        # List promotions for the operator
        api_instance.list_promotions_for_the_operator()
    except Exception as e:
        print("Exception when calling EndpointsApi->list_promotions_for_the_operator: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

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

# **list_targeted_players_for_operator**
> list_targeted_players_for_operator(list_targeted_players_for_operator_request=list_targeted_players_for_operator_request)

List targeted players for operator



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.list_targeted_players_for_operator_request import ListTargetedPlayersForOperatorRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    list_targeted_players_for_operator_request = iplaygames_api.ListTargetedPlayersForOperatorRequest() # ListTargetedPlayersForOperatorRequest |  (optional)

    try:
        # List targeted players for operator
        api_instance.list_targeted_players_for_operator(list_targeted_players_for_operator_request=list_targeted_players_for_operator_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->list_targeted_players_for_operator: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_targeted_players_for_operator_request** | [**ListTargetedPlayersForOperatorRequest**](ListTargetedPlayersForOperatorRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**401** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **manage_games_for_a_promotion**
> manage_games_for_a_promotion(id, manage_games_for_a_promotion_request=manage_games_for_a_promotion_request)

Manage games for a promotion



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.manage_games_for_a_promotion_request import ManageGamesForAPromotionRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.
    manage_games_for_a_promotion_request = iplaygames_api.ManageGamesForAPromotionRequest() # ManageGamesForAPromotionRequest |  (optional)

    try:
        # Manage games for a promotion
        api_instance.manage_games_for_a_promotion(id, manage_games_for_a_promotion_request=manage_games_for_a_promotion_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->manage_games_for_a_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 
 **manage_games_for_a_promotion_request** | [**ManageGamesForAPromotionRequest**](ManageGamesForAPromotionRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **manually_distribute_prizes_for_a_period**
> manually_distribute_prizes_for_a_period(id, period_id)

Manually distribute prizes for a period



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.
    period_id = 'architecto' # str | 

    try:
        # Manually distribute prizes for a period
        api_instance.manually_distribute_prizes_for_a_period(id, period_id)
    except Exception as e:
        print("Exception when calling EndpointsApi->manually_distribute_prizes_for_a_period: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 
 **period_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **manually_trigger_pool_release**
> manually_trigger_pool_release(pool_id)

Manually trigger pool release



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    pool_id = 'architecto' # str | 

    try:
        # Manually trigger pool release
        api_instance.manually_trigger_pool_release(pool_id)
    except Exception as e:
        print("Exception when calling EndpointsApi->manually_trigger_pool_release: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **opt_in_operator_to_a_platformnetwork_promotion**
> opt_in_operator_to_a_platformnetwork_promotion(id)

Opt-in operator to a platform/network promotion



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.

    try:
        # Opt-in operator to a platform/network promotion
        api_instance.opt_in_operator_to_a_platformnetwork_promotion(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->opt_in_operator_to_a_platformnetwork_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **opt_out_operator_from_a_platformnetwork_promotion**
> opt_out_operator_from_a_platformnetwork_promotion(id)

Opt-out operator from a platform/network promotion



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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.

    try:
        # Opt-out operator from a platform/network promotion
        api_instance.opt_out_operator_from_a_platformnetwork_promotion(id)
    except Exception as e:
        print("Exception when calling EndpointsApi->opt_out_operator_from_a_platformnetwork_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_api_v1_game_transactions_export**
> post_api_v1_game_transactions_export(post_api_v1_game_transactions_export_request)





### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.post_api_v1_game_transactions_export_request import PostApiV1GameTransactionsExportRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    post_api_v1_game_transactions_export_request = iplaygames_api.PostApiV1GameTransactionsExportRequest() # PostApiV1GameTransactionsExportRequest | 

    try:
        # 
        api_instance.post_api_v1_game_transactions_export(post_api_v1_game_transactions_export_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->post_api_v1_game_transactions_export: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_api_v1_game_transactions_export_request** | [**PostApiV1GameTransactionsExportRequest**](PostApiV1GameTransactionsExportRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_games_from_a_jackpot_pool_type**
> remove_games_from_a_jackpot_pool_type(remove_games_from_a_jackpot_pool_type_request)

Remove games from a jackpot pool type



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.remove_games_from_a_jackpot_pool_type_request import RemoveGamesFromAJackpotPoolTypeRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    remove_games_from_a_jackpot_pool_type_request = iplaygames_api.RemoveGamesFromAJackpotPoolTypeRequest() # RemoveGamesFromAJackpotPoolTypeRequest | 

    try:
        # Remove games from a jackpot pool type
        api_instance.remove_games_from_a_jackpot_pool_type(remove_games_from_a_jackpot_pool_type_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->remove_games_from_a_jackpot_pool_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **remove_games_from_a_jackpot_pool_type_request** | [**RemoveGamesFromAJackpotPoolTypeRequest**](RemoveGamesFromAJackpotPoolTypeRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_grand_prize_expiration_date**
> set_grand_prize_expiration_date(pool_id, set_grand_prize_expiration_date_request)

Set grand prize expiration date



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.set_grand_prize_expiration_date_request import SetGrandPrizeExpirationDateRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    pool_id = 'architecto' # str | 
    set_grand_prize_expiration_date_request = iplaygames_api.SetGrandPrizeExpirationDateRequest() # SetGrandPrizeExpirationDateRequest | 

    try:
        # Set grand prize expiration date
        api_instance.set_grand_prize_expiration_date(pool_id, set_grand_prize_expiration_date_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->set_grand_prize_expiration_date: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | **str**|  | 
 **set_grand_prize_expiration_date_request** | [**SetGrandPrizeExpirationDateRequest**](SetGrandPrizeExpirationDateRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_promotion**
> update_a_promotion(id, update_a_promotion_request=update_a_promotion_request)

Update a promotion



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.update_a_promotion_request import UpdateAPromotionRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the promotion.
    update_a_promotion_request = iplaygames_api.UpdateAPromotionRequest() # UpdateAPromotionRequest |  (optional)

    try:
        # Update a promotion
        api_instance.update_a_promotion(id, update_a_promotion_request=update_a_promotion_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->update_a_promotion: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the promotion. | 
 **update_a_promotion_request** | [**UpdateAPromotionRequest**](UpdateAPromotionRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_an_external_game**
> update_an_external_game(id, update_an_external_game_request=update_an_external_game_request)

Update an external game



### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.update_an_external_game_request import UpdateAnExternalGameRequest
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
    api_instance = iplaygames_api.EndpointsApi(api_client)
    id = 'architecto' # str | The ID of the external game.
    update_an_external_game_request = iplaygames_api.UpdateAnExternalGameRequest() # UpdateAnExternalGameRequest |  (optional)

    try:
        # Update an external game
        api_instance.update_an_external_game(id, update_an_external_game_request=update_an_external_game_request)
    except Exception as e:
        print("Exception when calling EndpointsApi->update_an_external_game: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the external game. | 
 **update_an_external_game_request** | [**UpdateAnExternalGameRequest**](UpdateAnExternalGameRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

