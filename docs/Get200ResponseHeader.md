# Get200ResponseHeader


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_code** | **str** |  | [optional] 
**response_date** | **str** |  | [optional] 
**api_version** | **str** |  | [optional] 

## Example

```python
from royal_mail_delivery_office_finder.models.get200_response_header import Get200ResponseHeader

# TODO update the JSON string below
json = "{}"
# create an instance of Get200ResponseHeader from a JSON string
get200_response_header_instance = Get200ResponseHeader.from_json(json)
# print the JSON string representation of the object
print(Get200ResponseHeader.to_json())

# convert the object into a dict
get200_response_header_dict = get200_response_header_instance.to_dict()
# create an instance of Get200ResponseHeader from a dict
get200_response_header_from_dict = Get200ResponseHeader.from_dict(get200_response_header_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


