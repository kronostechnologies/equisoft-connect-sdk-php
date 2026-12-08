# # ContactContactAddress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Address unique identifier |
**isMain** | **bool** | Is the contact main address | [optional] [default to false]
**isPostal** | **bool** | Is the contact postal address | [optional] [default to false]
**type** | [**\Equisoft\SDK\EquisoftConnect\Model\FieldValue**](FieldValue.md) | Address type |
**line1** | **string** | Address line 1 | [optional] [default to '']
**line2** | **string** | Address line 2 | [optional] [default to '']
**stateProvince** | **string** | Address state or province | [optional] [default to '']
**country** | **string** | Country | [optional] [default to '']
**postalCode** | **string** | Postal code | [optional] [default to '']
**dateSince** | **\DateTime** | Date since | [optional]
**city** | **string** | City | [optional] [default to '']
**locked** | **bool** | Is address locked for modifications | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
