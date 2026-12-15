# SummaryCategoryTotalsObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OtherActivity** | **float32** | Total non-recurring activity, in the user&#39;s default currency, for the category within the given date range.&lt;br&gt; The total activity for the category is the sum of this and the recurring_activity. | 
**RecurringActivity** | **float32** | Total recurring activity, in the user&#39;s default currency, for the category within the given date range.&lt;br&gt; The total activity for the category is the sum of this and the other_activity. | 
**Budgeted** | Pointer to **NullableFloat32** | Total budgeted amount, in the user&#39;s default currency, for the category within the given date range or &#x60;null&#x60; if the category is not budgeted. This property is omitted from a non-aligned response.&lt;p&gt; For a category group, this is the group&#39;s budget when one is set. Otherwise, it is the sum of its subcategories&#39; budgets. When the group has a budget, its subcategories&#39; budgets are not added to it. | [optional] 
**Available** | Pointer to **NullableFloat32** | Total amount of funds available, in the user&#39;s default currency, for the category within the given date range. This property is omitted from a non-aligned response.  When rollover applies to a category, &#x60;available&#x60; is &#x60;null&#x60; for an aligned range covering several budget periods because the range has no single amount available. Request one budget period to get the amount available at its end.  How this value is calculated depends on whether the category belongs to a group and how rollover is configured:  - **Category group budgeted as a group:** The group&#39;s budget, plus any rolled-over funds, minus activity for the group and all its subcategories. - **Subcategory of a group budgeted as a group:** Its own budget (zero when &#x60;budgeted&#x60; is &#x60;null&#x60;) minus its own activity. It does not include rolled-over funds and can be negative while the group still has funds; use the group&#39;s &#x60;available&#x60; to see what remains. - **Category group budgeted through its subcategories:** The sum of its subcategories&#39; &#x60;available&#x60; values. For an aligned range covering several budget periods, this is &#x60;null&#x60; when any subcategory&#39;s &#x60;available&#x60; is &#x60;null&#x60;. - **Category not in a group or subcategory of a group budgeted through its subcategories:** Its budget minus its activity. When &#x60;rollover_option&#x60; is &#x60;same category&#x60;, it also includes funds carried from prior periods. For &#x60;general pool&#x60; rollover and for income categories, carried funds are returned in &#x60;rollover_pool&#x60; instead of &#x60;available&#x60;. | [optional] 
**RolloverBalance** | Pointer to **float32** | The amount, in the user&#39;s default currency, that this category carries into the budget period covered by the request. &#x60;available&#x60; equals this value plus &#x60;budgeted&#x60; (treat &#x60;null&#x60; as zero) minus the category&#39;s activity for the request. This property is returned only for an aligned response that covers a single budget period.  Whether this property is returned, and what it includes, depends on the category&#39;s grouping and rollover settings:  - **Category group budgeted as a group:** When &#x60;rollover_option&#x60; is &#x60;same category&#x60;, &#x60;rollover_balance&#x60; is one balance for the whole group, including all subcategory activity. - **Subcategory of a group budgeted as a group:** This property is omitted because the group carries one balance for the whole group. - **Category group budgeted through its subcategories:** &#x60;rollover_balance&#x60; is returned when at least one subcategory uses &#x60;same category&#x60; rollover. It is the sum of the &#x60;totals.rollover_balance&#x60; values for those subcategories. The group continues to omit &#x60;rollover_option&#x60;. - **Category not in a group or subcategory of a group budgeted through its subcategories:** &#x60;rollover_balance&#x60; is present only when &#x60;rollover_option&#x60; is &#x60;same category&#x60;. For categories with a &#x60;general pool&#x60; rollover, see &#x60;rollover_pool&#x60; for the amount of funds in the pool (requires &#x60;include_rollover_pool&#x3D;true&#x60;). | [optional] 
**RecurringRemaining** | **float32** | Total expected recurring activity, in the user&#39;s default currency, that has not yet occurred for the category within the given date range. | 
**RecurringExpected** | **float32** | Total expected recurring activity for the category within the given date range. | 

## Methods

### NewSummaryCategoryTotalsObject

`func NewSummaryCategoryTotalsObject(otherActivity float32, recurringActivity float32, recurringRemaining float32, recurringExpected float32, ) *SummaryCategoryTotalsObject`

NewSummaryCategoryTotalsObject instantiates a new SummaryCategoryTotalsObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSummaryCategoryTotalsObjectWithDefaults

`func NewSummaryCategoryTotalsObjectWithDefaults() *SummaryCategoryTotalsObject`

NewSummaryCategoryTotalsObjectWithDefaults instantiates a new SummaryCategoryTotalsObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOtherActivity

`func (o *SummaryCategoryTotalsObject) GetOtherActivity() float32`

GetOtherActivity returns the OtherActivity field if non-nil, zero value otherwise.

### GetOtherActivityOk

`func (o *SummaryCategoryTotalsObject) GetOtherActivityOk() (*float32, bool)`

GetOtherActivityOk returns a tuple with the OtherActivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOtherActivity

`func (o *SummaryCategoryTotalsObject) SetOtherActivity(v float32)`

SetOtherActivity sets OtherActivity field to given value.


### GetRecurringActivity

`func (o *SummaryCategoryTotalsObject) GetRecurringActivity() float32`

GetRecurringActivity returns the RecurringActivity field if non-nil, zero value otherwise.

### GetRecurringActivityOk

`func (o *SummaryCategoryTotalsObject) GetRecurringActivityOk() (*float32, bool)`

GetRecurringActivityOk returns a tuple with the RecurringActivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecurringActivity

`func (o *SummaryCategoryTotalsObject) SetRecurringActivity(v float32)`

SetRecurringActivity sets RecurringActivity field to given value.


### GetBudgeted

`func (o *SummaryCategoryTotalsObject) GetBudgeted() float32`

GetBudgeted returns the Budgeted field if non-nil, zero value otherwise.

### GetBudgetedOk

`func (o *SummaryCategoryTotalsObject) GetBudgetedOk() (*float32, bool)`

GetBudgetedOk returns a tuple with the Budgeted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBudgeted

`func (o *SummaryCategoryTotalsObject) SetBudgeted(v float32)`

SetBudgeted sets Budgeted field to given value.

### HasBudgeted

`func (o *SummaryCategoryTotalsObject) HasBudgeted() bool`

HasBudgeted returns a boolean if a field has been set.

### SetBudgetedNil

`func (o *SummaryCategoryTotalsObject) SetBudgetedNil(b bool)`

 SetBudgetedNil sets the value for Budgeted to be an explicit nil

### UnsetBudgeted
`func (o *SummaryCategoryTotalsObject) UnsetBudgeted()`

UnsetBudgeted ensures that no value is present for Budgeted, not even an explicit nil
### GetAvailable

`func (o *SummaryCategoryTotalsObject) GetAvailable() float32`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *SummaryCategoryTotalsObject) GetAvailableOk() (*float32, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *SummaryCategoryTotalsObject) SetAvailable(v float32)`

SetAvailable sets Available field to given value.

### HasAvailable

`func (o *SummaryCategoryTotalsObject) HasAvailable() bool`

HasAvailable returns a boolean if a field has been set.

### SetAvailableNil

`func (o *SummaryCategoryTotalsObject) SetAvailableNil(b bool)`

 SetAvailableNil sets the value for Available to be an explicit nil

### UnsetAvailable
`func (o *SummaryCategoryTotalsObject) UnsetAvailable()`

UnsetAvailable ensures that no value is present for Available, not even an explicit nil
### GetRolloverBalance

`func (o *SummaryCategoryTotalsObject) GetRolloverBalance() float32`

GetRolloverBalance returns the RolloverBalance field if non-nil, zero value otherwise.

### GetRolloverBalanceOk

`func (o *SummaryCategoryTotalsObject) GetRolloverBalanceOk() (*float32, bool)`

GetRolloverBalanceOk returns a tuple with the RolloverBalance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRolloverBalance

`func (o *SummaryCategoryTotalsObject) SetRolloverBalance(v float32)`

SetRolloverBalance sets RolloverBalance field to given value.

### HasRolloverBalance

`func (o *SummaryCategoryTotalsObject) HasRolloverBalance() bool`

HasRolloverBalance returns a boolean if a field has been set.

### GetRecurringRemaining

`func (o *SummaryCategoryTotalsObject) GetRecurringRemaining() float32`

GetRecurringRemaining returns the RecurringRemaining field if non-nil, zero value otherwise.

### GetRecurringRemainingOk

`func (o *SummaryCategoryTotalsObject) GetRecurringRemainingOk() (*float32, bool)`

GetRecurringRemainingOk returns a tuple with the RecurringRemaining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecurringRemaining

`func (o *SummaryCategoryTotalsObject) SetRecurringRemaining(v float32)`

SetRecurringRemaining sets RecurringRemaining field to given value.


### GetRecurringExpected

`func (o *SummaryCategoryTotalsObject) GetRecurringExpected() float32`

GetRecurringExpected returns the RecurringExpected field if non-nil, zero value otherwise.

### GetRecurringExpectedOk

`func (o *SummaryCategoryTotalsObject) GetRecurringExpectedOk() (*float32, bool)`

GetRecurringExpectedOk returns a tuple with the RecurringExpected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecurringExpected

`func (o *SummaryCategoryTotalsObject) SetRecurringExpected(v float32)`

SetRecurringExpected sets RecurringExpected field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


