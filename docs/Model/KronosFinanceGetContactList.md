# # KronosFinanceGetContactList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stat** | **string** | Status of the request that has been made. Can be &#39;ok&#39; or &#39;fail&#39;. | [optional] [default to '']
**errorCode** | **string** | If the request has failed, this element will contain the error code related to the problem encountered. | [optional] [default to '']
**errorMsg** | **string** | If the request has failed, this element will contain the error message related to the problem encountered. | [optional] [default to '']
**contacts** | [**\Equisoft\SDK\EquisoftConnect\Model\KronosFinanceContactListItem[]**](KronosFinanceContactListItem.md) | List of contacts. | [optional] [default to [[]]]
**sourceKey** | **string** | A unique hash representing the source of these data. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
