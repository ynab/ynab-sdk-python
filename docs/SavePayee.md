# SavePayee


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the payee.  It must not match another payee&#39;s name, ignoring case, or start with \&quot;Transfer : \&quot;, \&quot;Starting Balance\&quot;, \&quot;Manual Balance Adjustment\&quot; or \&quot;Reconciliation Balance Adjustment\&quot;. Transfer payees cannot be renamed. | [optional] 
**hidden** | **bool** | Whether or not the payee is hidden.  Transfer payees cannot be hidden. | [optional] 
**categorization** | [**PayeeCategorization**](PayeeCategorization.md) |  | [optional] 
**default_category_id** | **UUID** | The category to always use.  Only used when categorization is \&quot;fixed\&quot;, and required then unless the payee already has one.  It must be Ready to Assign or a visible category that is not a credit card payment category. | [optional] 

## Example

```python
from ynab.models.save_payee import SavePayee

# TODO update the JSON string below
json = "{}"
# create an instance of SavePayee from a JSON string
save_payee_instance = SavePayee.from_json(json)
# print the JSON string representation of the object
print(SavePayee.to_json())

# convert the object into a dict
save_payee_dict = save_payee_instance.to_dict()
# create an instance of SavePayee from a dict
save_payee_from_dict = SavePayee.from_dict(save_payee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


