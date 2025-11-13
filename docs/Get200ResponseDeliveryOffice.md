# Get200ResponseDeliveryOffice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**office_details** | [**Get200ResponseDeliveryOfficeOfficeDetails**](Get200ResponseDeliveryOfficeOfficeDetails.md) |  | [optional] 
**business_days** | [**List[Get200ResponseDeliveryOfficeBusinessDaysInner]**](Get200ResponseDeliveryOfficeBusinessDaysInner.md) |  | [optional] 
**location_details** | [**Get200ResponseDeliveryOfficeLocationDetails**](Get200ResponseDeliveryOfficeLocationDetails.md) |  | [optional] 
**facilities** | **List[str]** |  | [optional] 

## Example

```python
from royal_mail_delivery_office_finder.models.get200_response_delivery_office import Get200ResponseDeliveryOffice

# TODO update the JSON string below
json = "{}"
# create an instance of Get200ResponseDeliveryOffice from a JSON string
get200_response_delivery_office_instance = Get200ResponseDeliveryOffice.from_json(json)
# print the JSON string representation of the object
print(Get200ResponseDeliveryOffice.to_json())

# convert the object into a dict
get200_response_delivery_office_dict = get200_response_delivery_office_instance.to_dict()
# create an instance of Get200ResponseDeliveryOffice from a dict
get200_response_delivery_office_from_dict = Get200ResponseDeliveryOffice.from_dict(get200_response_delivery_office_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


