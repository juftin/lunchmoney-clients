# lunchmoney.TransactionsBulkApi

All URIs are relative to *https://api.lunchmoney.dev/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_new_transactions**](TransactionsBulkApi.md#create_new_transactions) | **POST** /transactions | Insert one or more transactions.
[**delete_transactions**](TransactionsBulkApi.md#delete_transactions) | **DELETE** /transactions | Bulk delete existing transactions
[**get_all_transactions**](TransactionsBulkApi.md#get_all_transactions) | **GET** /transactions | Get all transactions
[**update_transactions**](TransactionsBulkApi.md#update_transactions) | **PUT** /transactions | Update multiple transactions


# **create_new_transactions**
> InsertTransactionsResponseObject create_new_transactions(create_new_transactions_request)

Insert one or more transactions.

Use this endpoint to add transactions to a budget.<p>
The request body for this endpoint must include a list of transactions with at least one transaction and not more than 500 transactions to insert.<p>
The successful request to this endpoint will return a response body which will include two arrays:<br> - `transactions`: A list of transactions that were successfully inserted.<br> - `skipped_duplicates`: A list of transactions that were duplicates of existing transactions and were not inserted.<p>
For OAuth clients, returned transactions include the `files` property only when the client has the `transaction_attachments:read` scope.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.create_new_transactions_request import CreateNewTransactionsRequest
from lunchmoney.models.insert_transactions_response_object import InsertTransactionsResponseObject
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
    api_instance = lunchmoney.TransactionsBulkApi(api_client)
    create_new_transactions_request = {"transactions":[{"date":"2024-12-01","amount":42.89,"payee":"Food Town","category_id":315163,"status":"reviewed"}]} # CreateNewTransactionsRequest | 

    try:
        # Insert one or more transactions.
        api_response = await api_instance.create_new_transactions(create_new_transactions_request)
        print("The response of TransactionsBulkApi->create_new_transactions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransactionsBulkApi->create_new_transactions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_new_transactions_request** | [**CreateNewTransactionsRequest**](CreateNewTransactionsRequest.md)|  | 

### Return type

[**InsertTransactionsResponseObject**](InsertTransactionsResponseObject.md)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_transactions**
> delete_transactions(delete_transactions_request)

Bulk delete existing transactions

Deletes the transaction with the IDs specified in the request body.<p>
If any of the specified transactions are a split transaction or a split parent, or if any are a grouped transactions or part of a transaction group, the request will fail with a suggestion on how to unsplit or ungroup the transaction(s) prior to deletion. This will also fail if any of the specified transaction IDs do not exist.<p>
Otherwise, the specified transactions are deleted.<p>
<span class="red-text"><strong>Use with caution. This action is not reversible!</strong></span>

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.delete_transactions_request import DeleteTransactionsRequest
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
    api_instance = lunchmoney.TransactionsBulkApi(api_client)
    delete_transactions_request = {"ids":[2112150653,2112150654,2112150655]} # DeleteTransactionsRequest | 

    try:
        # Bulk delete existing transactions
        await api_instance.delete_transactions(delete_transactions_request)
    except Exception as e:
        print("Exception when calling TransactionsBulkApi->delete_transactions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delete_transactions_request** | [**DeleteTransactionsRequest**](DeleteTransactionsRequest.md)|  | 

### Return type

void (empty response body)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**400** | Not Found |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**404** | Not Found |  -  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_all_transactions**
> GetAllTransactions200Response get_all_transactions(start_date=start_date, end_date=end_date, created_since=created_since, updated_since=updated_since, manual_account_id=manual_account_id, plaid_account_id=plaid_account_id, recurring_id=recurring_id, category_id=category_id, tag_id=tag_id, is_group_parent=is_group_parent, status=status, is_pending=is_pending, include_pending=include_pending, include_metadata=include_metadata, include_split_parents=include_split_parents, include_group_children=include_group_children, include_children=include_children, include_files=include_files, limit=limit, offset=offset)

Get all transactions

Retrieve a list of all transactions associated with a user's account. <br>If called with no parameters, this endpoint will return the most recent transactions, up to the specified `limit`.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.get_all_transactions200_response import GetAllTransactions200Response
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
    api_instance = lunchmoney.TransactionsBulkApi(api_client)
    start_date = '2013-10-20' # date | Indicates the beginning of the time period to fetch transactions for. If omitted, the most recent transactions will be returned. See `limit`. Required if end_date exists. <br> (optional)
    end_date = '2013-10-20' # date | Indicates the end of the time period to fetch transactions for. Required if start_date exists.  (optional)
    created_since = lunchmoney.GetAllTransactionsCreatedSinceParameter() # GetAllTransactionsCreatedSinceParameter | Filter transactions to those created after the specified timestamp. Accepts either a date (YYYY-MM-DD) or ISO 8601 datetime string. Date-only values are interpreted as midnight UTC (00:00:00Z). (optional)
    updated_since = lunchmoney.GetAllTransactionsCreatedSinceParameter() # GetAllTransactionsCreatedSinceParameter | Filter transactions to those updated after the specified timestamp. Accepts either a date (YYYY-MM-DD) or ISO 8601 datetime string. Date-only values are interpreted as midnight UTC (00:00:00Z). (optional)
    manual_account_id = 219909 # int | Filter transactions to those associated with specified manual account ID or set this to 0 to omit any transactions from manual accounts. Setting both this and `plaid_account_id` to 0 will return transactions with no account. These are listed as \"Cash Transactions\" in the Lunch Money app.<br> Note that transaction groups are not associated with any account. If you want the response to include transactions from transaction groups, set the `include_group_children` query parameter to `true` when filtering by manual accounts. (optional)
    plaid_account_id = 119807 # int | Filter transactions to those associated with specified plaid account ID or set this to 0 to omit any transactions from plaid accounts. Setting both this and `manual_account_id` to 0 will return transactions with no account. These are listed as \"Cash Transactions\" in the Lunch Money app.<br> Note that transaction groups are not associated with any account. If you want the response to include transactions from transaction groups, set the `include_group_children` query parameter to `true` when filtering by plaid accounts. (optional)
    recurring_id = 994069 # int | Filter transactions to those associated with the specified recurring item ID. (optional)
    category_id = 83 # int | Filter transactions to those associated with the specified category ID. Will also match category groups. Set this to 0 to return only uncategorized transactions. (optional)
    tag_id = 56 # int | Filter transactions to those that have the specified tag ID (optional)
    is_group_parent = True # bool | Filter by group (returns only transaction groups if `true`) (optional)
    status = 'unreviewed' # str | Filter transactions to those with the specified status:<br> - `reviewed`: Only user reviewed transactions or those that were automatically marked as reviewed due to reviewed recurring_item logic<br> - `unreviewed`: Only transactions that need to be reviewed<br> - `delete_pending`: Only transactions that require manual intervention because the plaid account deleted this transaction after it was updated by the user. (optional)
    is_pending = true # bool | Filter transactions by pending status. Set to `true` to return only pending transactions, or `false` to return only non-pending transactions. When this parameter is set, it takes precedence over `include_pending`. Note: Pending transactions always have a status of `unreviewed`, so when setting this parameter to `true`, either omit the `status` parameter or set it to `unreviewed`. (optional)
    include_pending = False # bool | By default, pending transactions are excluded from results. Set to `true` to include imported transactions with a pending status in the results. This query param is ignored if the `is_pending` query param is also set. (optional) (default to False)
    include_metadata = False # bool | By default, custom and plaid metadata are not included in the response. Set to true if you'd like the returned transaction objects to include any metadata associated with the transactions. (optional) (default to False)
    include_split_parents = False # bool | By default, transactions that were split into multiple transactions are not included in the response. Set to true if you'd like the returned transaction objects to include transactions that were split into multiple transactions. Use with caution, as this data is normally not exposed after the split transactions are created. (optional) (default to False)
    include_group_children = False # bool | By default, individual transactions that joined into a transaction group are not included in the response. Set to true if you'd like the returned transactions objects to include any transactions that joined into a transaction group. (optional) (default to False)
    include_children = False # bool | By default, the `children` property is not included in the response. Set to true if you'd like the children property to be populated with the transactions that make up a transaction group, or, if the `include_split_parents` query param is also set, the transactions that were split from a parent transaction. (optional) (default to False)
    include_files = False # bool | By default, the `files` property is not included in the response. Set to true if you'd like the responses to include a list of objects that describe any files attached to the transactions. OAuth clients must have both `transactions:read` and `transaction_attachments:read`; otherwise the request returns a `403` `insufficient_scope` error. (optional) (default to False)
    limit = 1000 # int | Sets the maximum number of transactions to return. Defaults to `1000`. When more transactions match, `has_more` is `true`. See [Pagination](https://lunchmoney.dev/pagination) (optional) (default to 1000)
    offset = 56 # int | Sets the number of matching transactions to skip before returning results. Increase this query parameter for each page. See [Pagination](https://lunchmoney.dev/pagination) (optional)

    try:
        # Get all transactions
        api_response = await api_instance.get_all_transactions(start_date=start_date, end_date=end_date, created_since=created_since, updated_since=updated_since, manual_account_id=manual_account_id, plaid_account_id=plaid_account_id, recurring_id=recurring_id, category_id=category_id, tag_id=tag_id, is_group_parent=is_group_parent, status=status, is_pending=is_pending, include_pending=include_pending, include_metadata=include_metadata, include_split_parents=include_split_parents, include_group_children=include_group_children, include_children=include_children, include_files=include_files, limit=limit, offset=offset)
        print("The response of TransactionsBulkApi->get_all_transactions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransactionsBulkApi->get_all_transactions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| Indicates the beginning of the time period to fetch transactions for. If omitted, the most recent transactions will be returned. See &#x60;limit&#x60;. Required if end_date exists. &lt;br&gt; | [optional] 
 **end_date** | **date**| Indicates the end of the time period to fetch transactions for. Required if start_date exists.  | [optional] 
 **created_since** | [**GetAllTransactionsCreatedSinceParameter**](.md)| Filter transactions to those created after the specified timestamp. Accepts either a date (YYYY-MM-DD) or ISO 8601 datetime string. Date-only values are interpreted as midnight UTC (00:00:00Z). | [optional] 
 **updated_since** | [**GetAllTransactionsCreatedSinceParameter**](.md)| Filter transactions to those updated after the specified timestamp. Accepts either a date (YYYY-MM-DD) or ISO 8601 datetime string. Date-only values are interpreted as midnight UTC (00:00:00Z). | [optional] 
 **manual_account_id** | **int**| Filter transactions to those associated with specified manual account ID or set this to 0 to omit any transactions from manual accounts. Setting both this and &#x60;plaid_account_id&#x60; to 0 will return transactions with no account. These are listed as \&quot;Cash Transactions\&quot; in the Lunch Money app.&lt;br&gt; Note that transaction groups are not associated with any account. If you want the response to include transactions from transaction groups, set the &#x60;include_group_children&#x60; query parameter to &#x60;true&#x60; when filtering by manual accounts. | [optional] 
 **plaid_account_id** | **int**| Filter transactions to those associated with specified plaid account ID or set this to 0 to omit any transactions from plaid accounts. Setting both this and &#x60;manual_account_id&#x60; to 0 will return transactions with no account. These are listed as \&quot;Cash Transactions\&quot; in the Lunch Money app.&lt;br&gt; Note that transaction groups are not associated with any account. If you want the response to include transactions from transaction groups, set the &#x60;include_group_children&#x60; query parameter to &#x60;true&#x60; when filtering by plaid accounts. | [optional] 
 **recurring_id** | **int**| Filter transactions to those associated with the specified recurring item ID. | [optional] 
 **category_id** | **int**| Filter transactions to those associated with the specified category ID. Will also match category groups. Set this to 0 to return only uncategorized transactions. | [optional] 
 **tag_id** | **int**| Filter transactions to those that have the specified tag ID | [optional] 
 **is_group_parent** | **bool**| Filter by group (returns only transaction groups if &#x60;true&#x60;) | [optional] 
 **status** | **str**| Filter transactions to those with the specified status:&lt;br&gt; - &#x60;reviewed&#x60;: Only user reviewed transactions or those that were automatically marked as reviewed due to reviewed recurring_item logic&lt;br&gt; - &#x60;unreviewed&#x60;: Only transactions that need to be reviewed&lt;br&gt; - &#x60;delete_pending&#x60;: Only transactions that require manual intervention because the plaid account deleted this transaction after it was updated by the user. | [optional] 
 **is_pending** | **bool**| Filter transactions by pending status. Set to &#x60;true&#x60; to return only pending transactions, or &#x60;false&#x60; to return only non-pending transactions. When this parameter is set, it takes precedence over &#x60;include_pending&#x60;. Note: Pending transactions always have a status of &#x60;unreviewed&#x60;, so when setting this parameter to &#x60;true&#x60;, either omit the &#x60;status&#x60; parameter or set it to &#x60;unreviewed&#x60;. | [optional] 
 **include_pending** | **bool**| By default, pending transactions are excluded from results. Set to &#x60;true&#x60; to include imported transactions with a pending status in the results. This query param is ignored if the &#x60;is_pending&#x60; query param is also set. | [optional] [default to False]
 **include_metadata** | **bool**| By default, custom and plaid metadata are not included in the response. Set to true if you&#39;d like the returned transaction objects to include any metadata associated with the transactions. | [optional] [default to False]
 **include_split_parents** | **bool**| By default, transactions that were split into multiple transactions are not included in the response. Set to true if you&#39;d like the returned transaction objects to include transactions that were split into multiple transactions. Use with caution, as this data is normally not exposed after the split transactions are created. | [optional] [default to False]
 **include_group_children** | **bool**| By default, individual transactions that joined into a transaction group are not included in the response. Set to true if you&#39;d like the returned transactions objects to include any transactions that joined into a transaction group. | [optional] [default to False]
 **include_children** | **bool**| By default, the &#x60;children&#x60; property is not included in the response. Set to true if you&#39;d like the children property to be populated with the transactions that make up a transaction group, or, if the &#x60;include_split_parents&#x60; query param is also set, the transactions that were split from a parent transaction. | [optional] [default to False]
 **include_files** | **bool**| By default, the &#x60;files&#x60; property is not included in the response. Set to true if you&#39;d like the responses to include a list of objects that describe any files attached to the transactions. OAuth clients must have both &#x60;transactions:read&#x60; and &#x60;transaction_attachments:read&#x60;; otherwise the request returns a &#x60;403&#x60; &#x60;insufficient_scope&#x60; error. | [optional] [default to False]
 **limit** | **int**| Sets the maximum number of transactions to return. Defaults to &#x60;1000&#x60;. When more transactions match, &#x60;has_more&#x60; is &#x60;true&#x60;. See [Pagination](https://lunchmoney.dev/pagination) | [optional] [default to 1000]
 **offset** | **int**| Sets the number of matching transactions to skip before returning results. Increase this query parameter for each page. See [Pagination](https://lunchmoney.dev/pagination) | [optional] 

### Return type

[**GetAllTransactions200Response**](GetAllTransactions200Response.md)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns an array of transactions. &lt;br&gt;&lt;br&gt;The &#x60;has_more&#x60; property is set to &#x60;true&#x60; if more transactions are available. See [Pagination](https://lunchmoney.dev/pagination) |  -  |
**400** | Invalid request parameters |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**403** | Forbidden. The OAuth access token is missing one or more scopes required for this request. The &#x60;WWW-Authenticate&#x60; header lists every scope the request requires, including any the client already has. |  * WWW-Authenticate - Bearer challenge identifying the error as &#x60;insufficient_scope&#x60; and listing every scope required for the request as made. When several scopes are required, they appear in one challenge, space-separated. <br>  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_transactions**
> UpdateTransactions200Response update_transactions(update_transactions_request)

Update multiple transactions

Modifies the properties of multiple existing transactions in a single request.<br><br>
You may submit complete transaction objects from the response returned by a `GET /transactions` in the request body for each transaction, however only certain properties can be updated using this API. The following system set properties are accepted in the request body, but their values will be ignored: `id`, `to_base`, `is_pending`, `created_at`, `updated_at`, `source`, and `plaid_metadata`.<br><br>
Transactions that have been previously split or grouped may not be modified by this endpoint. Therefore the `is_split_parent`, `split_parent_id`, `is_group_parent`, `group_parent_id`, and `children` properties are also ignored when provided in the request body.<br><br>
Each transaction in the array **must** include an `id` property to identify which transaction to update, along with at least one other property to be updated. For example, a transaction object that contains only an `id` and `category_id` property is valid.<br><br>
The request can include between 1 and 500 transactions to update in a single call.<br><br>
**Rules and review status.** After the update is saved, any of the account's rules that are set to run on update are evaluated against each updated transaction in the request. A matching rule can change the category, payee, notes, tags or review status, or split or delete the transaction, and its changes are applied after, and can override, the values in your request, including `status`. The response reflects the final state. This endpoint does not create rules, and it does not apply the `auto_review_transaction_on_update` or `auto_create_category_rules` preferences. Omitting `status` leaves it unchanged unless a rule changes it. There is currently no request option to skip or create rules, and this endpoint takes no query parameters.<br><br> For OAuth clients, returned transactions include the `files` property only when the client has the `transaction_attachments:read` scope.

### Example

* OAuth Authentication (oauth2Security):
* Bearer (JWT) Authentication (bearerSecurity):

```python
import lunchmoney
from lunchmoney.models.update_transactions200_response import UpdateTransactions200Response
from lunchmoney.models.update_transactions_request import UpdateTransactionsRequest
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
    api_instance = lunchmoney.TransactionsBulkApi(api_client)
    update_transactions_request = {"transactions":[{"id":2112150654,"category_id":315162,"notes":"Treat restaurants the same as groceries"},{"id":2112150649,"category_id":315162,"notes":"Treat restaurants the same as groceries"},{"id":2112140372,"category_id":315162,"notes":"Treat restaurants the same as groceries"}]} # UpdateTransactionsRequest | 

    try:
        # Update multiple transactions
        api_response = await api_instance.update_transactions(update_transactions_request)
        print("The response of TransactionsBulkApi->update_transactions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransactionsBulkApi->update_transactions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_transactions_request** | [**UpdateTransactionsRequest**](UpdateTransactionsRequest.md)|  | 

### Return type

[**UpdateTransactions200Response**](UpdateTransactions200Response.md)

### Authorization

[oauth2Security](../README.md#oauth2Security), [bearerSecurity](../README.md#bearerSecurity)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Transactions successfully updated |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized. This error occurs when an invalid API token is passed to the request. |  -  |
**429** | Too Many Requests. Retry your request after the number of seconds specified in the retry-after header. |  -  |
**500** | Internal Server Error. Contact support. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

