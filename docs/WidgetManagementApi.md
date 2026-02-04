# iplaygames_api.WidgetManagementApi

All URIs are relative to *https://api.iplaygames.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_revoke_tokens**](WidgetManagementApi.md#bulk_revoke_tokens) | **POST** /api/v1/widget/tokens/bulk-revoke | Bulk revoke tokens
[**generate_a_widget_token**](WidgetManagementApi.md#generate_a_widget_token) | **POST** /api/v1/widget/tokens | Generate a widget token
[**get_domain_details**](WidgetManagementApi.md#get_domain_details) | **GET** /api/v1/widget/domains/{id} | Get domain details
[**get_token_details**](WidgetManagementApi.md#get_token_details) | **GET** /api/v1/widget/tokens/{id} | Get token details
[**list_registered_domains**](WidgetManagementApi.md#list_registered_domains) | **GET** /api/v1/widget/domains | List registered domains
[**list_widget_tokens**](WidgetManagementApi.md#list_widget_tokens) | **GET** /api/v1/widget/tokens | List widget tokens
[**regenerate_domain_token**](WidgetManagementApi.md#regenerate_domain_token) | **POST** /api/v1/widget/domains/{id}/regenerate-token | Regenerate domain token
[**register_a_new_domain**](WidgetManagementApi.md#register_a_new_domain) | **POST** /api/v1/widget/domains | Register a new domain
[**remove_a_domain**](WidgetManagementApi.md#remove_a_domain) | **DELETE** /api/v1/widget/domains/{id} | Remove a domain
[**revoke_a_token**](WidgetManagementApi.md#revoke_a_token) | **DELETE** /api/v1/widget/tokens/{id} | Revoke a token
[**update_domain_settings**](WidgetManagementApi.md#update_domain_settings) | **PUT** /api/v1/widget/domains/{id} | Update domain settings


# **bulk_revoke_tokens**
> BulkRevokeTokens200Response bulk_revoke_tokens(bulk_revoke_tokens_request)

Bulk revoke tokens

Revoke multiple widget tokens at once

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.bulk_revoke_tokens200_response import BulkRevokeTokens200Response
from iplaygames_api.models.bulk_revoke_tokens_request import BulkRevokeTokensRequest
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    bulk_revoke_tokens_request = iplaygames_api.BulkRevokeTokensRequest() # BulkRevokeTokensRequest | 

    try:
        # Bulk revoke tokens
        api_response = api_instance.bulk_revoke_tokens(bulk_revoke_tokens_request)
        print("The response of WidgetManagementApi->bulk_revoke_tokens:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->bulk_revoke_tokens: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulk_revoke_tokens_request** | [**BulkRevokeTokensRequest**](BulkRevokeTokensRequest.md)|  | 

### Return type

[**BulkRevokeTokens200Response**](BulkRevokeTokens200Response.md)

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

# **generate_a_widget_token**
> GenerateAWidgetToken201Response generate_a_widget_token(generate_a_widget_token_request)

Generate a widget token

Generate a new widget token for embedding. Requires domain_token for authentication.

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.generate_a_widget_token201_response import GenerateAWidgetToken201Response
from iplaygames_api.models.generate_a_widget_token_request import GenerateAWidgetTokenRequest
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    generate_a_widget_token_request = iplaygames_api.GenerateAWidgetTokenRequest() # GenerateAWidgetTokenRequest | 

    try:
        # Generate a widget token
        api_response = api_instance.generate_a_widget_token(generate_a_widget_token_request)
        print("The response of WidgetManagementApi->generate_a_widget_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->generate_a_widget_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **generate_a_widget_token_request** | [**GenerateAWidgetTokenRequest**](GenerateAWidgetTokenRequest.md)|  | 

### Return type

[**GenerateAWidgetToken201Response**](GenerateAWidgetToken201Response.md)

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

# **get_domain_details**
> GetDomainDetails200Response get_domain_details(id)

Get domain details

Get details of a specific registered domain

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.get_domain_details200_response import GetDomainDetails200Response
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    id = 1 # int | The domain ID.

    try:
        # Get domain details
        api_response = api_instance.get_domain_details(id)
        print("The response of WidgetManagementApi->get_domain_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->get_domain_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The domain ID. | 

### Return type

[**GetDomainDetails200Response**](GetDomainDetails200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_token_details**
> GetTokenDetails200Response get_token_details(id)

Get token details

Get details of a specific widget token

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.get_token_details200_response import GetTokenDetails200Response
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    id = 1 # int | The token ID.

    try:
        # Get token details
        api_response = api_instance.get_token_details(id)
        print("The response of WidgetManagementApi->get_token_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->get_token_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The token ID. | 

### Return type

[**GetTokenDetails200Response**](GetTokenDetails200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_registered_domains**
> ListRegisteredDomains200Response list_registered_domains()

List registered domains

Get all registered widget domains for the authenticated operator

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.list_registered_domains200_response import ListRegisteredDomains200Response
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)

    try:
        # List registered domains
        api_response = api_instance.list_registered_domains()
        print("The response of WidgetManagementApi->list_registered_domains:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->list_registered_domains: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ListRegisteredDomains200Response**](ListRegisteredDomains200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_widget_tokens**
> ListWidgetTokens200Response list_widget_tokens(domain_id=domain_id, active=active)

List widget tokens

Get all widget tokens for the authenticated operator

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.list_widget_tokens200_response import ListWidgetTokens200Response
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    domain_id = 1 # int | optional Filter by domain ID. (optional)
    active = true # bool | optional Filter by active status. (optional)

    try:
        # List widget tokens
        api_response = api_instance.list_widget_tokens(domain_id=domain_id, active=active)
        print("The response of WidgetManagementApi->list_widget_tokens:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->list_widget_tokens: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain_id** | **int**| optional Filter by domain ID. | [optional] 
 **active** | **bool**| optional Filter by active status. | [optional] 

### Return type

[**ListWidgetTokens200Response**](ListWidgetTokens200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **regenerate_domain_token**
> RegenerateDomainToken200Response regenerate_domain_token(id)

Regenerate domain token

Generate a new domain_token (invalidates all existing widget tokens)

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.regenerate_domain_token200_response import RegenerateDomainToken200Response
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    id = 1 # int | The domain ID.

    try:
        # Regenerate domain token
        api_response = api_instance.regenerate_domain_token(id)
        print("The response of WidgetManagementApi->regenerate_domain_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->regenerate_domain_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The domain ID. | 

### Return type

[**RegenerateDomainToken200Response**](RegenerateDomainToken200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **register_a_new_domain**
> RegisterANewDomain201Response register_a_new_domain(register_a_new_domain_request)

Register a new domain

Register a domain that can embed widgets. Returns a domain_token used to generate widget tokens.

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.register_a_new_domain201_response import RegisterANewDomain201Response
from iplaygames_api.models.register_a_new_domain_request import RegisterANewDomainRequest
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    register_a_new_domain_request = iplaygames_api.RegisterANewDomainRequest() # RegisterANewDomainRequest | 

    try:
        # Register a new domain
        api_response = api_instance.register_a_new_domain(register_a_new_domain_request)
        print("The response of WidgetManagementApi->register_a_new_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->register_a_new_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **register_a_new_domain_request** | [**RegisterANewDomainRequest**](RegisterANewDomainRequest.md)|  | 

### Return type

[**RegisterANewDomain201Response**](RegisterANewDomain201Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**422** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_a_domain**
> RemoveADomain200Response remove_a_domain(id)

Remove a domain

Remove a registered domain and revoke all its tokens

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.remove_a_domain200_response import RemoveADomain200Response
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    id = 1 # int | The domain ID.

    try:
        # Remove a domain
        api_response = api_instance.remove_a_domain(id)
        print("The response of WidgetManagementApi->remove_a_domain:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->remove_a_domain: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The domain ID. | 

### Return type

[**RemoveADomain200Response**](RemoveADomain200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_a_token**
> RevokeAToken200Response revoke_a_token(id)

Revoke a token

Revoke a widget token (cannot be undone)

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.revoke_a_token200_response import RevokeAToken200Response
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    id = 1 # int | The token ID.

    try:
        # Revoke a token
        api_response = api_instance.revoke_a_token(id)
        print("The response of WidgetManagementApi->revoke_a_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->revoke_a_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The token ID. | 

### Return type

[**RevokeAToken200Response**](RevokeAToken200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_domain_settings**
> UpdateDomainSettings200Response update_domain_settings(id, update_domain_settings_request=update_domain_settings_request)

Update domain settings

Update a registered domain's settings

### Example

* Bearer Authentication (default):

```python
import iplaygames_api
from iplaygames_api.models.update_domain_settings200_response import UpdateDomainSettings200Response
from iplaygames_api.models.update_domain_settings_request import UpdateDomainSettingsRequest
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
    api_instance = iplaygames_api.WidgetManagementApi(api_client)
    id = 1 # int | The domain ID.
    update_domain_settings_request = iplaygames_api.UpdateDomainSettingsRequest() # UpdateDomainSettingsRequest |  (optional)

    try:
        # Update domain settings
        api_response = api_instance.update_domain_settings(id, update_domain_settings_request=update_domain_settings_request)
        print("The response of WidgetManagementApi->update_domain_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WidgetManagementApi->update_domain_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| The domain ID. | 
 **update_domain_settings_request** | [**UpdateDomainSettingsRequest**](UpdateDomainSettingsRequest.md)|  | [optional] 

### Return type

[**UpdateDomainSettings200Response**](UpdateDomainSettings200Response.md)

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

