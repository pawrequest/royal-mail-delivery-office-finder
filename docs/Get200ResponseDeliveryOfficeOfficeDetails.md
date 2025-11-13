# Get200ResponseDeliveryOfficeOfficeDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**address1** | **str** |  | [optional] 
**address2** | **str** |  | [optional] 
**address3** | **str** |  | [optional] 
**address4** | **str** |  | [optional] 
**address5** | **str** |  | [optional] 
**address6** | **str** |  | [optional] 
**address7** | **str** |  | [optional] 
**address8** | **str** |  | [optional] 
**postcode** | **str** |  | [optional] 

## Example

```python
from royal_mail_delivery_office_finder.models.get200_response_delivery_office_office_details import Get200ResponseDeliveryOfficeOfficeDetails

# TODO update the JSON string below
json = "{}"
# create an instance of Get200ResponseDeliveryOfficeOfficeDetails from a JSON string
get200_response_delivery_office_office_details_instance = Get200ResponseDeliveryOfficeOfficeDetails.from_json(json)
# print the JSON string representation of the object
print(Get200ResponseDeliveryOfficeOfficeDetails.to_json())

# convert the object into a dict
get200_response_delivery_office_office_details_dict = get200_response_delivery_office_office_details_instance.to_dict()
# create an instance of Get200ResponseDeliveryOfficeOfficeDetails from a dict
get200_response_delivery_office_office_details_from_dict = Get200ResponseDeliveryOfficeOfficeDetails.from_dict(get200_response_delivery_office_office_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


