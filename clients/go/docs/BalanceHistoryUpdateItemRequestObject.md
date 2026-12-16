# BalanceHistoryUpdateItemRequestObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Month** | **string** | Calendar month to upsert, in YYYY-MM format. Must be a past month. The current month cannot be written through PUT endpoints.  | 
**Balance** | [**BalanceHistoryUpdateItemRequestObjectBalance**](BalanceHistoryUpdateItemRequestObjectBalance.md) |  | 
**Id** | Pointer to **int32** | System-defined balance history entry id. Ignored if set. | [optional] 
**Symbol** | Pointer to **NullableString** | Optional for crypto balances. If set, it must match the account&#39;s symbol. Tolerated for deleted-account balances. Do not provide this for manual or Plaid balances. On the synced crypto path endpoint, if provided it must match the &#x60;symbol&#x60; path parameter.  | [optional] 
**CryptoBalance** | Pointer to **NullableString** | Optional crypto quantity for crypto_manual, crypto_synced, and deleted balances. Do not provide this for manual or Plaid balances. | [optional] 
**Currency** | Pointer to [**CurrencyEnum**](CurrencyEnum.md) | Optional currency for this balance entry. If omitted, it defaults to the account currency for manual/Plaid accounts, or the user&#39;s primary currency for crypto/deleted accounts. | [optional] 
**ToBase** | Pointer to **float64** | System-defined historical balance converted to the user&#39;s primary currency. Ignored if set. Use &#x60;balance&#x60; to update the historical balance. | [optional] 

## Methods

### NewBalanceHistoryUpdateItemRequestObject

`func NewBalanceHistoryUpdateItemRequestObject(month string, balance BalanceHistoryUpdateItemRequestObjectBalance, ) *BalanceHistoryUpdateItemRequestObject`

NewBalanceHistoryUpdateItemRequestObject instantiates a new BalanceHistoryUpdateItemRequestObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBalanceHistoryUpdateItemRequestObjectWithDefaults

`func NewBalanceHistoryUpdateItemRequestObjectWithDefaults() *BalanceHistoryUpdateItemRequestObject`

NewBalanceHistoryUpdateItemRequestObjectWithDefaults instantiates a new BalanceHistoryUpdateItemRequestObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMonth

`func (o *BalanceHistoryUpdateItemRequestObject) GetMonth() string`

GetMonth returns the Month field if non-nil, zero value otherwise.

### GetMonthOk

`func (o *BalanceHistoryUpdateItemRequestObject) GetMonthOk() (*string, bool)`

GetMonthOk returns a tuple with the Month field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonth

`func (o *BalanceHistoryUpdateItemRequestObject) SetMonth(v string)`

SetMonth sets Month field to given value.


### GetBalance

`func (o *BalanceHistoryUpdateItemRequestObject) GetBalance() BalanceHistoryUpdateItemRequestObjectBalance`

GetBalance returns the Balance field if non-nil, zero value otherwise.

### GetBalanceOk

`func (o *BalanceHistoryUpdateItemRequestObject) GetBalanceOk() (*BalanceHistoryUpdateItemRequestObjectBalance, bool)`

GetBalanceOk returns a tuple with the Balance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBalance

`func (o *BalanceHistoryUpdateItemRequestObject) SetBalance(v BalanceHistoryUpdateItemRequestObjectBalance)`

SetBalance sets Balance field to given value.


### GetId

`func (o *BalanceHistoryUpdateItemRequestObject) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BalanceHistoryUpdateItemRequestObject) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BalanceHistoryUpdateItemRequestObject) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *BalanceHistoryUpdateItemRequestObject) HasId() bool`

HasId returns a boolean if a field has been set.

### GetSymbol

`func (o *BalanceHistoryUpdateItemRequestObject) GetSymbol() string`

GetSymbol returns the Symbol field if non-nil, zero value otherwise.

### GetSymbolOk

`func (o *BalanceHistoryUpdateItemRequestObject) GetSymbolOk() (*string, bool)`

GetSymbolOk returns a tuple with the Symbol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSymbol

`func (o *BalanceHistoryUpdateItemRequestObject) SetSymbol(v string)`

SetSymbol sets Symbol field to given value.

### HasSymbol

`func (o *BalanceHistoryUpdateItemRequestObject) HasSymbol() bool`

HasSymbol returns a boolean if a field has been set.

### SetSymbolNil

`func (o *BalanceHistoryUpdateItemRequestObject) SetSymbolNil(b bool)`

 SetSymbolNil sets the value for Symbol to be an explicit nil

### UnsetSymbol
`func (o *BalanceHistoryUpdateItemRequestObject) UnsetSymbol()`

UnsetSymbol ensures that no value is present for Symbol, not even an explicit nil
### GetCryptoBalance

`func (o *BalanceHistoryUpdateItemRequestObject) GetCryptoBalance() string`

GetCryptoBalance returns the CryptoBalance field if non-nil, zero value otherwise.

### GetCryptoBalanceOk

`func (o *BalanceHistoryUpdateItemRequestObject) GetCryptoBalanceOk() (*string, bool)`

GetCryptoBalanceOk returns a tuple with the CryptoBalance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCryptoBalance

`func (o *BalanceHistoryUpdateItemRequestObject) SetCryptoBalance(v string)`

SetCryptoBalance sets CryptoBalance field to given value.

### HasCryptoBalance

`func (o *BalanceHistoryUpdateItemRequestObject) HasCryptoBalance() bool`

HasCryptoBalance returns a boolean if a field has been set.

### SetCryptoBalanceNil

`func (o *BalanceHistoryUpdateItemRequestObject) SetCryptoBalanceNil(b bool)`

 SetCryptoBalanceNil sets the value for CryptoBalance to be an explicit nil

### UnsetCryptoBalance
`func (o *BalanceHistoryUpdateItemRequestObject) UnsetCryptoBalance()`

UnsetCryptoBalance ensures that no value is present for CryptoBalance, not even an explicit nil
### GetCurrency

`func (o *BalanceHistoryUpdateItemRequestObject) GetCurrency() CurrencyEnum`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *BalanceHistoryUpdateItemRequestObject) GetCurrencyOk() (*CurrencyEnum, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *BalanceHistoryUpdateItemRequestObject) SetCurrency(v CurrencyEnum)`

SetCurrency sets Currency field to given value.

### HasCurrency

`func (o *BalanceHistoryUpdateItemRequestObject) HasCurrency() bool`

HasCurrency returns a boolean if a field has been set.

### GetToBase

`func (o *BalanceHistoryUpdateItemRequestObject) GetToBase() float64`

GetToBase returns the ToBase field if non-nil, zero value otherwise.

### GetToBaseOk

`func (o *BalanceHistoryUpdateItemRequestObject) GetToBaseOk() (*float64, bool)`

GetToBaseOk returns a tuple with the ToBase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToBase

`func (o *BalanceHistoryUpdateItemRequestObject) SetToBase(v float64)`

SetToBase sets ToBase field to given value.

### HasToBase

`func (o *BalanceHistoryUpdateItemRequestObject) HasToBase() bool`

HasToBase returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


