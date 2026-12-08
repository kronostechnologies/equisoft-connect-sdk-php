# # ExtractionsDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**database** | **string** | Database name. |
**recipient** | **string** | Recipient of the extraction. |
**users** | [**\Equisoft\SDK\EquisoftConnect\Model\ActorIdentity[]**](ActorIdentity.md) | List of users associated with the extraction. Empty list means all users. | [optional] [default to [[]]]
**includeDocuments** | **bool** | Indicates whether to include documents in the extraction. | [optional] [default to true]
**includeGroups** | **bool** | Indicates whether to include groups in the extraction. | [optional] [default to false]
**resume** | **bool** | Indicates whether the extraction is a resume. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
