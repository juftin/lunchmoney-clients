# SummaryCategoryTotalsObject

Total activity for the given category within the given date range when it is aligned with the budget period setting.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**other_activity** | **float** | Total non-recurring activity, in the user&#39;s default currency, for the category within the given date range.&lt;br&gt; The total activity for the category is the sum of this and the recurring_activity. | 
**recurring_activity** | **float** | Total recurring activity, in the user&#39;s default currency, for the category within the given date range.&lt;br&gt; The total activity for the category is the sum of this and the other_activity. | 
**budgeted** | **float** | Total budgeted amount, in the user&#39;s default currency, for the category within the given date range or &#x60;null&#x60; if the category is not budgeted. This property is omitted from a non-aligned response.&lt;p&gt; For a category group, this is the group&#39;s budget when one is set. Otherwise, it is the sum of its subcategories&#39; budgets. When the group has a budget, its subcategories&#39; budgets are not added to it. | [optional] 
**available** | **float** | Total amount of funds available, in the user&#39;s default currency, for the category within the given date range. This property is omitted from a non-aligned response.  When rollover applies to a category, &#x60;available&#x60; is &#x60;null&#x60; for an aligned range covering several budget periods because the range has no single amount available. Request one budget period to get the amount available at its end.  How this value is calculated depends on whether the category belongs to a group and how rollover is configured:  - **Category group budgeted as a group:** The group&#39;s budget, plus any rolled-over funds, minus activity for the group and all its subcategories. - **Subcategory of a group budgeted as a group:** Its own budget (zero when &#x60;budgeted&#x60; is &#x60;null&#x60;) minus its own activity. It does not include rolled-over funds and can be negative while the group still has funds; use the group&#39;s &#x60;available&#x60; to see what remains. - **Category group budgeted through its subcategories:** The sum of its subcategories&#39; &#x60;available&#x60; values. For an aligned range covering several budget periods, this is &#x60;null&#x60; when any subcategory&#39;s &#x60;available&#x60; is &#x60;null&#x60;. - **Category not in a group or subcategory of a group budgeted through its subcategories:** Its budget minus its activity. When &#x60;rollover_option&#x60; is &#x60;same category&#x60;, it also includes funds carried from prior periods. For &#x60;general pool&#x60; rollover and for income categories, carried funds are returned in &#x60;rollover_pool&#x60; instead of &#x60;available&#x60;. | [optional] 
**rollover_balance** | **float** | The amount, in the user&#39;s default currency, that this category carries into the budget period covered by the request. &#x60;available&#x60; equals this value plus &#x60;budgeted&#x60; (treat &#x60;null&#x60; as zero) minus the category&#39;s activity for the request. This property is returned only for an aligned response that covers a single budget period.  Whether this property is returned, and what it includes, depends on the category&#39;s grouping and rollover settings:  - **Category group budgeted as a group:** When &#x60;rollover_option&#x60; is &#x60;same category&#x60;, &#x60;rollover_balance&#x60; is one balance for the whole group, including all subcategory activity. - **Subcategory of a group budgeted as a group:** This property is omitted because the group carries one balance for the whole group. - **Category group budgeted through its subcategories:** &#x60;rollover_balance&#x60; is returned when at least one subcategory uses &#x60;same category&#x60; rollover. It is the sum of the &#x60;totals.rollover_balance&#x60; values for those subcategories. The group continues to omit &#x60;rollover_option&#x60;. - **Category not in a group or subcategory of a group budgeted through its subcategories:** &#x60;rollover_balance&#x60; is present only when &#x60;rollover_option&#x60; is &#x60;same category&#x60;. For categories with a &#x60;general pool&#x60; rollover, see &#x60;rollover_pool&#x60; for the amount of funds in the pool (requires &#x60;include_rollover_pool&#x3D;true&#x60;). | [optional] 
**recurring_remaining** | **float** | Total expected recurring activity, in the user&#39;s default currency, that has not yet occurred for the category within the given date range. | 
**recurring_expected** | **float** | Total expected recurring activity for the category within the given date range. | 

## Example

```python
from lunchmoney.models.summary_category_totals_object import SummaryCategoryTotalsObject

# TODO update the JSON string below
json = "{}"
# create an instance of SummaryCategoryTotalsObject from a JSON string
summary_category_totals_object_instance = SummaryCategoryTotalsObject.from_json(json)
# print the JSON string representation of the object
print(SummaryCategoryTotalsObject.to_json())

# convert the object into a dict
summary_category_totals_object_dict = summary_category_totals_object_instance.to_dict()
# create an instance of SummaryCategoryTotalsObject from a dict
summary_category_totals_object_from_dict = SummaryCategoryTotalsObject.from_dict(summary_category_totals_object_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


