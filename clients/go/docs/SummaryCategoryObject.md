# SummaryCategoryObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CategoryId** | **int32** | ID of the category associated with the totals. | 
**IsIncome** | **bool** | Whether this is an income category or a subcategory of an income group. Income rollover uses the account-wide &#x60;budget_rollover_left_to_budget&#x60; setting, so &#x60;rollover_option&#x60; and &#x60;totals.rollover_balance&#x60; are omitted when this is &#x60;true&#x60;. | 
**ExcludeFromBudget** | **bool** | Whether this category has Exclude from Budgets enabled. Categories for which this is &#x60;true&#x60; are shown only when [&#x60;include_exclude_from_budgets&#x60;](#tag/summary/GET/summary) is &#x60;true&#x60;, and their &#x60;rollover_option&#x60; and &#x60;totals.rollover_balance&#x60; are omitted. | 
**IsGroup** | **bool** | Whether this category is a category group. | 
**GroupId** | **NullableInt32** | For a subcategory, the ID of its [category group](#tag/categories). This is &#x60;null&#x60; for a category group and for a category that is not in a group. | 
**GroupBudgetEnabled** | **NullableBool** | How a category group is budgeted. &#x60;true&#x60; means the group is budgeted as a group (the default). &#x60;false&#x60; means it is budgeted through its subcategories. This is &#x60;null&#x60; for categories that are not part of a group.&lt;p&gt; This applies to income and expense groups and describes budgeting only when &#x60;exclude_from_budget&#x60; is &#x60;false&#x60;. | 
**RolloverOption** | Pointer to **NullableString** | The rollover setting for this category&#39;s budget. &#x60;same category&#x60; carries unspent funds into the category&#39;s next budget period. &#x60;general pool&#x60; adds them to the general rollover pool, returned as &#x60;rollover_pool&#x60; when &#x60;include_rollover_pool&#x60; is &#x60;true&#x60;. &#x60;null&#x60; means rollover is turned off for this category.&lt;p&gt; For a group budgeted as a group (&#x60;group_budget_enabled&#x60; is &#x60;true&#x60;), use the group&#39;s value; its subcategories omit this property. For a group budgeted through its subcategories (&#x60;group_budget_enabled&#x60; is &#x60;false&#x60;), use each subcategory&#39;s value; the group omits this property.&lt;p&gt; This property is also omitted for income categories, whose rollover uses &#x60;budget_rollover_left_to_budget&#x60; from [GET /budgets/settings](#tag/budgets/GET/budgets/settings), and for categories with &#x60;exclude_from_budget&#x60; set to &#x60;true&#x60;.&lt;p&gt; For an aligned response covering a single budget period, &#x60;totals.rollover_balance&#x60; describes any same-category rollover balance carried into the period. | [optional] 
**Totals** | [**SummaryCategoryTotalsObject**](SummaryCategoryTotalsObject.md) |  | 
**Occurrences** | Pointer to [**[]SummaryCategoryOccurrenceObject**](SummaryCategoryOccurrenceObject.md) | A list of objects describing the budget activity for each period within the range. This property is only present when &#x60;include_occurrences&#x60; is true.&lt;p&gt; For aligned ranges, there is one occurrence for each budget period in the range; for non-aligned, only periods fully contained in the range are included.&lt;p&gt; If &#x60;include_past_budget_dates&#x60; is also &#x60;true&#x60;, the three budget periods prior to the range are also included. | [optional] 

## Methods

### NewSummaryCategoryObject

`func NewSummaryCategoryObject(categoryId int32, isIncome bool, excludeFromBudget bool, isGroup bool, groupId NullableInt32, groupBudgetEnabled NullableBool, totals SummaryCategoryTotalsObject, ) *SummaryCategoryObject`

NewSummaryCategoryObject instantiates a new SummaryCategoryObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSummaryCategoryObjectWithDefaults

`func NewSummaryCategoryObjectWithDefaults() *SummaryCategoryObject`

NewSummaryCategoryObjectWithDefaults instantiates a new SummaryCategoryObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCategoryId

`func (o *SummaryCategoryObject) GetCategoryId() int32`

GetCategoryId returns the CategoryId field if non-nil, zero value otherwise.

### GetCategoryIdOk

`func (o *SummaryCategoryObject) GetCategoryIdOk() (*int32, bool)`

GetCategoryIdOk returns a tuple with the CategoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryId

`func (o *SummaryCategoryObject) SetCategoryId(v int32)`

SetCategoryId sets CategoryId field to given value.


### GetIsIncome

`func (o *SummaryCategoryObject) GetIsIncome() bool`

GetIsIncome returns the IsIncome field if non-nil, zero value otherwise.

### GetIsIncomeOk

`func (o *SummaryCategoryObject) GetIsIncomeOk() (*bool, bool)`

GetIsIncomeOk returns a tuple with the IsIncome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsIncome

`func (o *SummaryCategoryObject) SetIsIncome(v bool)`

SetIsIncome sets IsIncome field to given value.


### GetExcludeFromBudget

`func (o *SummaryCategoryObject) GetExcludeFromBudget() bool`

GetExcludeFromBudget returns the ExcludeFromBudget field if non-nil, zero value otherwise.

### GetExcludeFromBudgetOk

`func (o *SummaryCategoryObject) GetExcludeFromBudgetOk() (*bool, bool)`

GetExcludeFromBudgetOk returns a tuple with the ExcludeFromBudget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeFromBudget

`func (o *SummaryCategoryObject) SetExcludeFromBudget(v bool)`

SetExcludeFromBudget sets ExcludeFromBudget field to given value.


### GetIsGroup

`func (o *SummaryCategoryObject) GetIsGroup() bool`

GetIsGroup returns the IsGroup field if non-nil, zero value otherwise.

### GetIsGroupOk

`func (o *SummaryCategoryObject) GetIsGroupOk() (*bool, bool)`

GetIsGroupOk returns a tuple with the IsGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsGroup

`func (o *SummaryCategoryObject) SetIsGroup(v bool)`

SetIsGroup sets IsGroup field to given value.


### GetGroupId

`func (o *SummaryCategoryObject) GetGroupId() int32`

GetGroupId returns the GroupId field if non-nil, zero value otherwise.

### GetGroupIdOk

`func (o *SummaryCategoryObject) GetGroupIdOk() (*int32, bool)`

GetGroupIdOk returns a tuple with the GroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupId

`func (o *SummaryCategoryObject) SetGroupId(v int32)`

SetGroupId sets GroupId field to given value.


### SetGroupIdNil

`func (o *SummaryCategoryObject) SetGroupIdNil(b bool)`

 SetGroupIdNil sets the value for GroupId to be an explicit nil

### UnsetGroupId
`func (o *SummaryCategoryObject) UnsetGroupId()`

UnsetGroupId ensures that no value is present for GroupId, not even an explicit nil
### GetGroupBudgetEnabled

`func (o *SummaryCategoryObject) GetGroupBudgetEnabled() bool`

GetGroupBudgetEnabled returns the GroupBudgetEnabled field if non-nil, zero value otherwise.

### GetGroupBudgetEnabledOk

`func (o *SummaryCategoryObject) GetGroupBudgetEnabledOk() (*bool, bool)`

GetGroupBudgetEnabledOk returns a tuple with the GroupBudgetEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupBudgetEnabled

`func (o *SummaryCategoryObject) SetGroupBudgetEnabled(v bool)`

SetGroupBudgetEnabled sets GroupBudgetEnabled field to given value.


### SetGroupBudgetEnabledNil

`func (o *SummaryCategoryObject) SetGroupBudgetEnabledNil(b bool)`

 SetGroupBudgetEnabledNil sets the value for GroupBudgetEnabled to be an explicit nil

### UnsetGroupBudgetEnabled
`func (o *SummaryCategoryObject) UnsetGroupBudgetEnabled()`

UnsetGroupBudgetEnabled ensures that no value is present for GroupBudgetEnabled, not even an explicit nil
### GetRolloverOption

`func (o *SummaryCategoryObject) GetRolloverOption() string`

GetRolloverOption returns the RolloverOption field if non-nil, zero value otherwise.

### GetRolloverOptionOk

`func (o *SummaryCategoryObject) GetRolloverOptionOk() (*string, bool)`

GetRolloverOptionOk returns a tuple with the RolloverOption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloverOption

`func (o *SummaryCategoryObject) SetRolloverOption(v string)`

SetRolloverOption sets RolloverOption field to given value.

### HasRolloverOption

`func (o *SummaryCategoryObject) HasRolloverOption() bool`

HasRolloverOption returns a boolean if a field has been set.

### SetRolloverOptionNil

`func (o *SummaryCategoryObject) SetRolloverOptionNil(b bool)`

 SetRolloverOptionNil sets the value for RolloverOption to be an explicit nil

### UnsetRolloverOption
`func (o *SummaryCategoryObject) UnsetRolloverOption()`

UnsetRolloverOption ensures that no value is present for RolloverOption, not even an explicit nil
### GetTotals

`func (o *SummaryCategoryObject) GetTotals() SummaryCategoryTotalsObject`

GetTotals returns the Totals field if non-nil, zero value otherwise.

### GetTotalsOk

`func (o *SummaryCategoryObject) GetTotalsOk() (*SummaryCategoryTotalsObject, bool)`

GetTotalsOk returns a tuple with the Totals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotals

`func (o *SummaryCategoryObject) SetTotals(v SummaryCategoryTotalsObject)`

SetTotals sets Totals field to given value.


### GetOccurrences

`func (o *SummaryCategoryObject) GetOccurrences() []SummaryCategoryOccurrenceObject`

GetOccurrences returns the Occurrences field if non-nil, zero value otherwise.

### GetOccurrencesOk

`func (o *SummaryCategoryObject) GetOccurrencesOk() (*[]SummaryCategoryOccurrenceObject, bool)`

GetOccurrencesOk returns a tuple with the Occurrences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOccurrences

`func (o *SummaryCategoryObject) SetOccurrences(v []SummaryCategoryOccurrenceObject)`

SetOccurrences sets Occurrences field to given value.

### HasOccurrences

`func (o *SummaryCategoryObject) HasOccurrences() bool`

HasOccurrences returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


