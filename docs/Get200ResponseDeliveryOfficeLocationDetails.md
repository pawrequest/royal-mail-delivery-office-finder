# Get200ResponseDeliveryOfficeLocationDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**latitude** | **float** |  | [optional] 
**longitude** | **float** |  | [optional] 
**distance** | **int** |  | [optional] 

## Example

```python
from royal_mail_delivery_office_finder.models.get200_response_delivery_office_location_details import Get200ResponseDeliveryOfficeLocationDetails

# TODO update the JSON string below
json = "{}"
# create an instance of Get200ResponseDeliveryOfficeLocationDetails from a JSON string
get200_response_delivery_office_location_details_instance = Get200ResponseDeliveryOfficeLocationDetails.from_json(json)
# print the JSON string representation of the object
print(Get200ResponseDeliveryOfficeLocationDetails.to_json())

# convert the object into a dict
get200_response_delivery_office_location_details_dict = get200_response_delivery_office_location_details_instance.to_dict()
# create an instance of Get200ResponseDeliveryOfficeLocationDetails from a dict
get200_response_delivery_office_location_details_from_dict = Get200ResponseDeliveryOfficeLocationDetails.from_dict(get200_response_delivery_office_location_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


