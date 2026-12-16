# SummaryCategoryObject

List of each category's budget configuration and activity for the date range.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**category_id** | **int** | ID of the category associated with the totals. | 
**is_income** | **bool** | Whether this is an income category or a subcategory of an income group. Income rollover uses the account-wide &#x60;budget_rollover_left_to_budget&#x60; setting, so &#x60;rollover_option&#x60; and &#x60;totals.rollover_balance&#x60; are omitted when this is &#x60;true&#x60;. | 
**exclude_from_budget** | **bool** | Whether this category has Exclude from Budgets enabled. Categories for which this is &#x60;true&#x60; are shown only when [&#x60;include_exclude_from_budgets&#x60;](#tag/summary/GET/summary) is &#x60;true&#x60;, and their &#x60;rollover_option&#x60; and &#x60;totals.rollover_balance&#x60; are omitted. | 
**is_group** | **bool** | Whether this category is a category group. | 
**group_id** | **int** | For a subcategory, the ID of its [category group](#tag/categories). This is &#x60;null&#x60; for a category group and for a category that is not in a group. | 
**group_budget_enabled** | **bool** | How a category group is budgeted. &#x60;true&#x60; means the group is budgeted as a group (the default). &#x60;false&#x60; means it is budgeted through its subcategories. This is &#x60;null&#x60; for categories that are not part of a group.&lt;p&gt; This applies to income and expense groups and describes budgeting only when &#x60;exclude_from_budget&#x60; is &#x60;false&#x60;. | 
**rollover_option** | **str** | The rollover setting for this category&#39;s budget. &#x60;same category&#x60; carries unspent funds into the category&#39;s next budget period. &#x60;general pool&#x60; adds them to the general rollover pool, returned as &#x60;rollover_pool&#x60; when &#x60;include_rollover_pool&#x60; is &#x60;true&#x60;. &#x60;null&#x60; means rollover is turned off for this category.&lt;p&gt; For a group budgeted as a group (&#x60;group_budget_enabled&#x60; is &#x60;true&#x60;), use the group&#39;s value; its subcategories omit this property. For a group budgeted through its subcategories (&#x60;group_budget_enabled&#x60; is &#x60;false&#x60;), use each subcategory&#39;s value; the group omits this property.&lt;p&gt; This property is also omitted for income categories, whose rollover uses &#x60;budget_rollover_left_to_budget&#x60; from [GET /budgets/settings](#tag/budgets/GET/budgets/settings), and for categories with &#x60;exclude_from_budget&#x60; set to &#x60;true&#x60;.&lt;p&gt; For an aligned response covering a single budget period, &#x60;totals.rollover_balance&#x60; describes any same-category rollover balance carried into the period. | [optional] 
**totals** | [**SummaryCategoryTotalsObject**](SummaryCategoryTotalsObject.md) |  | 
**occurrences** | [**List[SummaryCategoryOccurrenceObject]**](SummaryCategoryOccurrenceObject.md) | A list of objects describing the budget activity for each period within the range. This property is only present when &#x60;include_occurrences&#x60; is true.&lt;p&gt; For aligned ranges, there is one occurrence for each budget period in the range; for non-aligned, only periods fully contained in the range are included.&lt;p&gt; If &#x60;include_past_budget_dates&#x60; is also &#x60;true&#x60;, the three budget periods prior to the range are also included. | [optional] 

## Example

```python
from lunchmoney.models.summary_category_object import SummaryCategoryObject

# TODO update the JSON string below
json = "{}"
# create an instance of SummaryCategoryObject from a JSON string
summary_category_object_instance = SummaryCategoryObject.from_json(json)
# print the JSON string representation of the object
print(SummaryCategoryObject.to_json())

# convert the object into a dict
summary_category_object_dict = summary_category_object_instance.to_dict()
# create an instance of SummaryCategoryObject from a dict
summary_category_object_from_dict = SummaryCategoryObject.from_dict(summary_category_object_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


