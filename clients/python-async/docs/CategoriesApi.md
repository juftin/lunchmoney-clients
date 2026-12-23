# lunchmoney.CategoriesApi

All URIs are relative to *https://api.lunchmoney.dev/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_category**](CategoriesApi.md#create_category) | **POST** /categories | Create a new category or category group
[**delete_category**](CategoriesApi.md#delete_category) | **DELETE** /categories/{id} | Delete a category or category group
[**get_all_categories**](CategoriesApi.md#get_all_categories) | **GET** /categories | Get all categories
[**get_category_by_id**](CategoriesApi.md#get_category_by_id) | **GET** /categories/{id} | Get a single category
[**update_category**](CategoriesApi.md#update_category) | **PUT** /categories/{id} | Update an existing category or category group


# **create_category**
> CategoryObject create_category(create_category_request_object)

Create a new category or category group

Creates a new category with the given name.<br> If `is_group` is `true`, creates a category group; use `children` to add categories to it. OAuth clients that set `children` may also need `categories:update`; see the `children` property for the exact requirement.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.category_object import CategoryObject
from lunchmoney.models.create_category_request_object import CreateCategoryRequestObject
from lunchmoney.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.lunchmoney.dev/v2
# See configuration.py for a list of all supported configuration parameters.
configuration = lunchmoney.Configuration(
    host = "https://api.lunchmoney.dev/v2"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Configure Bearer authorization (JWT): bearerSecurity
configuration = lunchmoney.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with lunchmoney.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = lunchmoney.CategoriesApi(api_client)
    create_category_request_object = {"name":"API Created Category","description":"Test description of created category","is_income":false,"exclude_from_budget":true,"exclude_from_totals":false,"is_group":false} # CreateCategoryRequestObject | 

    try:
        # Create a new category or category group
        api_response = await api_instance.create_category(create_category_request_object)
        print("The response of CategoriesApi->create_category:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CategoriesApi->create_category: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_category_request_object** | [**CreateCategoryRequestObject**](CreateCategoryRequestObject.md)|  | 

### Return type

[**CategoryObject**](CategoryObject.md)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Category or Category Group Object with the successfully created category or category group. |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**403** | Forbidden. The OAuth access token is missing one or more scopes required for this request. The &#x60;WWW-Authenticate&#x60; header lists every scope the request requires, including any the client already has. |  * WWW-Authenticate - Bearer challenge identifying the error as &#x60;insufficient_scope&#x60; and listing every scope required for the request as made. When several scopes are required, they appear in one challenge, space-separated. <br>  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_category**
> delete_category(id, force=force)

Delete a category or category group

Attempts to delete the single category or category group specified on the path. By default, this will only work if there are no dependencies, such as existing budgets for the category, categorized transactions, child categories for a category group, categorized recurring items, etc. If there are dependents, this endpoint will return an object that describes the number and type of existing dependencies.<br><br>
Set `force` to `true` to delete the category anyway.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.lunchmoney.dev/v2
# See configuration.py for a list of all supported configuration parameters.
configuration = lunchmoney.Configuration(
    host = "https://api.lunchmoney.dev/v2"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Configure Bearer authorization (JWT): bearerSecurity
configuration = lunchmoney.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with lunchmoney.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = lunchmoney.CategoriesApi(api_client)
    id = 83 # int | ID of the category to delete
    force = False # bool | Set to `true` to delete the category even when other data still references it. Without it, a category that has references is not deleted, and the response describes what is referencing it.<br><br> A forced delete also deletes any budgets set for the category. Transactions, recurring items and child categories are not deleted. They keep their details and simply lose the category, becoming uncategorized or, for child categories, ungrouped.<br><br> Rules need more attention after a forced delete. A rule that referenced the category loses that reference, so a rule that only set this category, or only matched on it, is disabled. A rule that did other things as well keeps running without the category part. Where the category was a matching condition, that means the rule now applies to more transactions than it did before, so review any rules that used the category after deleting it.<br><br> OAuth clients must have `categories:delete`, `transactions:update`, `budgets:delete`, and `categories:update`; otherwise the request returns a `403` `insufficient_scope` error. (optional) (default to False)

    try:
        # Delete a category or category group
        await api_instance.delete_category(id, force=force)
    except Exception as e:
        print("Exception when calling CategoriesApi->delete_category: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| ID of the category to delete | 
 **force** | **bool**| Set to &#x60;true&#x60; to delete the category even when other data still references it. Without it, a category that has references is not deleted, and the response describes what is referencing it.&lt;br&gt;&lt;br&gt; A forced delete also deletes any budgets set for the category. Transactions, recurring items and child categories are not deleted. They keep their details and simply lose the category, becoming uncategorized or, for child categories, ungrouped.&lt;br&gt;&lt;br&gt; Rules need more attention after a forced delete. A rule that referenced the category loses that reference, so a rule that only set this category, or only matched on it, is disabled. A rule that did other things as well keeps running without the category part. Where the category was a matching condition, that means the rule now applies to more transactions than it did before, so review any rules that used the category after deleting it.&lt;br&gt;&lt;br&gt; OAuth clients must have &#x60;categories:delete&#x60;, &#x60;transactions:update&#x60;, &#x60;budgets:delete&#x60;, and &#x60;categories:update&#x60;; otherwise the request returns a &#x60;403&#x60; &#x60;insufficient_scope&#x60; error. | [optional] [default to False]

### Return type

void (empty response body)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**403** | Forbidden. The OAuth access token is missing one or more scopes required for this request. The &#x60;WWW-Authenticate&#x60; header lists every scope the request requires, including any the client already has. |  * WWW-Authenticate - Bearer challenge identifying the error as &#x60;insufficient_scope&#x60; and listing every scope required for the request as made. When several scopes are required, they appear in one challenge, space-separated. <br>  |
**404** | Not Found |  -  |
**422** | Unprocessable Content |  -  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_all_categories**
> GetAllCategories200Response get_all_categories(format=format, is_group=is_group)

Get all categories

Retrieve a list of all categories associated with the user's account.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.get_all_categories200_response import GetAllCategories200Response
from lunchmoney.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.lunchmoney.dev/v2
# See configuration.py for a list of all supported configuration parameters.
configuration = lunchmoney.Configuration(
    host = "https://api.lunchmoney.dev/v2"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Configure Bearer authorization (JWT): bearerSecurity
configuration = lunchmoney.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with lunchmoney.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = lunchmoney.CategoriesApi(api_client)
    format = nested # str | If `nested`, returns top-level categories (either category groups or categories not part of a category group) in alphabetical order. Grouped categories are nested within the category group under the property `children`. A `flattened`, response is similar but it includes grouped categories at the top level.<br/><br/> Categories are sorted by their `order`. When `order` is null, they are listed in alphabetical order below other categories with an `order`. (optional) (default to nested)
    is_group = True # bool | If `false`, only categories not part of a category group are returned.<br> If `true`, only category groups are returned.<br> When set, the `format` parameter is ignored. (optional)

    try:
        # Get all categories
        api_response = await api_instance.get_all_categories(format=format, is_group=is_group)
        print("The response of CategoriesApi->get_all_categories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CategoriesApi->get_all_categories: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| If &#x60;nested&#x60;, returns top-level categories (either category groups or categories not part of a category group) in alphabetical order. Grouped categories are nested within the category group under the property &#x60;children&#x60;. A &#x60;flattened&#x60;, response is similar but it includes grouped categories at the top level.&lt;br/&gt;&lt;br/&gt; Categories are sorted by their &#x60;order&#x60;. When &#x60;order&#x60; is null, they are listed in alphabetical order below other categories with an &#x60;order&#x60;. | [optional] [default to nested]
 **is_group** | **bool**| If &#x60;false&#x60;, only categories not part of a category group are returned.&lt;br&gt; If &#x60;true&#x60;, only category groups are returned.&lt;br&gt; When set, the &#x60;format&#x60; parameter is ignored. | [optional] 

### Return type

[**GetAllCategories200Response**](GetAllCategories200Response.md)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A list of Category Objects |  -  |
**400** | Invalid request parameters |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_category_by_id**
> CategoryObject get_category_by_id(id)

Get a single category

Retrieve details of a specific category or category group by its ID.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.category_object import CategoryObject
from lunchmoney.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.lunchmoney.dev/v2
# See configuration.py for a list of all supported configuration parameters.
configuration = lunchmoney.Configuration(
    host = "https://api.lunchmoney.dev/v2"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Configure Bearer authorization (JWT): bearerSecurity
configuration = lunchmoney.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with lunchmoney.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = lunchmoney.CategoriesApi(api_client)
    id = 315174 # int | ID of the category to retrieve

    try:
        # Get a single category
        api_response = await api_instance.get_category_by_id(id)
        print("The response of CategoriesApi->get_category_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CategoriesApi->get_category_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| ID of the category to retrieve | 

### Return type

[**CategoryObject**](CategoryObject.md)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Category Object with the requested category or category group. |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**404** | Not Found |  -  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_category**
> CategoryObject update_category(id, update_category_request_object)

Update an existing category or category group

Modifies the properties of an existing category or category group.<br><br>
You may submit the response from a `GET /categories/{id}` as the request body; however, only certain properties can be updated using this API. The following properties are accepted in the request body but their values will be ignored: `id`, `is_group`, `updated_at`, `created_at`, and `order`.<br><br>
It is also possible to provide only the properties to be updated in the request body, as long as the request includes at least one of the properties that is not listed above. For example, a request body that contains only a `name` property is valid.<br><br>
It is not possible to use this API to convert a category to a category group, or vice versa, so while submitting a request body with the `is_group` property is tolerated, it will result in an error response if the value is changed.<br><br>
It is possible to modify the children of an existing category group with this API by setting the `children` attribute. If this is set, it will replace the existing children with the newly specified children. If the intention is to add or remove a single category, it is more straightforward to update the child category by specifying the new `group_id` attribute. If the goal is to add multiple new children or remove multiple existing children, it is recommended to first call the `GET /categories/{id}` endpoint to get the existing children and then modify the list as desired.<br><br>
String values in `children` name categories that do not exist yet and are created as part of this request. OAuth clients that include one or more strings in `children` must have both `categories:update` and `categories:create`; otherwise the request returns a `403` `insufficient_scope` error.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.category_object import CategoryObject
from lunchmoney.models.update_category_request_object import UpdateCategoryRequestObject
from lunchmoney.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.lunchmoney.dev/v2
# See configuration.py for a list of all supported configuration parameters.
configuration = lunchmoney.Configuration(
    host = "https://api.lunchmoney.dev/v2"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Configure Bearer authorization (JWT): bearerSecurity
configuration = lunchmoney.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with lunchmoney.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = lunchmoney.CategoriesApi(api_client)
    id = 83 # int | ID of the category to update
    update_category_request_object = {"name":"Updated Category Name","description":"Updated description of the category"} # UpdateCategoryRequestObject | 

    try:
        # Update an existing category or category group
        api_response = await api_instance.update_category(id, update_category_request_object)
        print("The response of CategoriesApi->update_category:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CategoriesApi->update_category: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| ID of the category to update | 
 **update_category_request_object** | [**UpdateCategoryRequestObject**](UpdateCategoryRequestObject.md)|  | 

### Return type

[**CategoryObject**](CategoryObject.md)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Category or Category Group updated successfully |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**403** | Forbidden. The OAuth access token is missing one or more scopes required for this request. The &#x60;WWW-Authenticate&#x60; header lists every scope the request requires, including any the client already has. |  * WWW-Authenticate - Bearer challenge identifying the error as &#x60;insufficient_scope&#x60; and listing every scope required for the request as made. When several scopes are required, they appear in one challenge, space-separated. <br>  |
**404** | Not Found |  -  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

