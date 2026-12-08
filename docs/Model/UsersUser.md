# # UsersUser

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The user&#39;s unique identifier (ID). |
**uuid** | **string** | The user&#39;s uuid. |
**displayName** | **string** | The user&#39;s full display name. |
**firstName** | **string** | The user&#39;s first name. |
**lastName** | **string** | The user&#39;s last name. |
**initials** | **string** | The user&#39;s initials. | [optional]
**locale** | **string** | The user&#39;s preferred locale. |
**email** | **string** | The user&#39;s eMail address. |
**role** | [**\Equisoft\SDK\EquisoftConnect\Model\UsersRole**](UsersRole.md) | The user&#39;s role. |
**aclDelegationAllowed** | **bool** | Whether the user can delegate ACL to other users | [optional]
**groups** | [**\Equisoft\SDK\EquisoftConnect\Model\UsersUserGroup[]**](UsersUserGroup.md) | User groups | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
