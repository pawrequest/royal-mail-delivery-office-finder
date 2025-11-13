# royal_mail_delivery_office_finder.DefaultApi

All URIs are relative to *https://api.royalmail.net/deliveryOffices*

Method | HTTP request | Description
------------- | ------------- | -------------
[**root_get**](DefaultApi.md#root_get) | **GET** / | Locates the delivery office for a given UK Postcode.


# **root_get**
> Get200Response root_get(postcode)

Locates the delivery office for a given UK Postcode.

Enter a postcode in the URL and the response JSON will contain the name, the address and the business hours of the Delivery Office dedicated to this postcode.

### Example

* Api Key Authentication (Client ID):
* OAuth Authentication (Bearer):
* Api Key Authentication (Client Secret):

```python
import royal_mail_delivery_office_finder
from royal_mail_delivery_office_finder.models.get200_response import Get200Response
from royal_mail_delivery_office_finder.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.royalmail.net/deliveryOffices
# See configuration.py for a list of all supported configuration parameters.
configuration = royal_mail_delivery_office_finder.Configuration(
    host = "https://api.royalmail.net/deliveryOffices"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: Client ID
configuration.api_key['Client ID'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['Client ID'] = 'Bearer'

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Configure API key authorization: Client Secret
configuration.api_key['Client Secret'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['Client Secret'] = 'Bearer'

# Enter a context with an instance of the API client
with royal_mail_delivery_office_finder.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = royal_mail_delivery_office_finder.DefaultApi(api_client)
    postcode = '{postcode}' # str | Enter UK Postcode to locate a delivery office for. (default to '{postcode}')

    try:
        # Locates the delivery office for a given UK Postcode.
        api_response = api_instance.root_get(postcode)
        print("The response of DefaultApi->root_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->root_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **postcode** | **str**| Enter UK Postcode to locate a delivery office for. | [default to &#39;{postcode}&#39;]

### Return type

[**Get200Response**](Get200Response.md)

### Authorization

[Client ID](../README.md#Client ID), [Bearer](../README.md#Bearer), [Client Secret](../README.md#Client Secret)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful query |  -  |
**400** | Bad request, invalid or incorrectly formatted postcode. |  -  |
**404** | Invalid Postcode |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

