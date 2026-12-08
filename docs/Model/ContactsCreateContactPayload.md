# # ContactsCreateContactPayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identification** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateIdentificationPayload**](ContactsCreateIdentificationPayload.md) |  |
**customFields** | [**array<string,\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateCustomFieldPayload>**](ContactsCreateCustomFieldPayload.md) | Custom fields keyed by system name | [optional]
**additionalInformation** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateAdditionalInformationPayload**](ContactsCreateAdditionalInformationPayload.md) |  | [optional]
**segmentation** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateSegmentationPayload**](ContactsCreateSegmentationPayload.md) |  | [optional]
**addresses** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateAddressPayload[]**](ContactsCreateAddressPayload.md) |  | [optional] [default to [[]]]
**phones** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreatePhonePayload[]**](ContactsCreatePhonePayload.md) |  | [optional] [default to [[]]]
**emails** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateEmailPayload[]**](ContactsCreateEmailPayload.md) |  | [optional] [default to [[]]]
**websites** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateWebsitePayload[]**](ContactsCreateWebsitePayload.md) |  | [optional] [default to [[]]]
**notes** | **string** |  | [optional]
**notesAdditionalInformation** | **string** |  | [optional]
**currentOccupation** | [**\Equisoft\SDK\EquisoftConnect\Model\ContactsCreateOccupationPayload**](ContactsCreateOccupationPayload.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
