# Get200ResponseDeliveryOfficeBusinessDaysInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**business_day** | **str** |  | [optional] 
**opening_times** | [**List[Get200ResponseDeliveryOfficeBusinessDaysInnerOpeningTimesInner]**](Get200ResponseDeliveryOfficeBusinessDaysInnerOpeningTimesInner.md) |  | [optional] 

## Example

```python
from royal_mail_delivery_office_finder.models.get200_response_delivery_office_business_days_inner import Get200ResponseDeliveryOfficeBusinessDaysInner

# TODO update the JSON string below
json = "{}"
# create an instance of Get200ResponseDeliveryOfficeBusinessDaysInner from a JSON string
get200_response_delivery_office_business_days_inner_instance = Get200ResponseDeliveryOfficeBusinessDaysInner.from_json(json)
# print the JSON string representation of the object
print(Get200ResponseDeliveryOfficeBusinessDaysInner.to_json())

# convert the object into a dict
get200_response_delivery_office_business_days_inner_dict = get200_response_delivery_office_business_days_inner_instance.to_dict()
# create an instance of Get200ResponseDeliveryOfficeBusinessDaysInner from a dict
get200_response_delivery_office_business_days_inner_from_dict = Get200ResponseDeliveryOfficeBusinessDaysInner.from_dict(get200_response_delivery_office_business_days_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


