# UpdateTierBlock

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for this block. | [optional] [readonly]
**type** | **string** | Identifies the block variant and determines which additional properties are present in it. |
**tags** | **string[]** | Semantic labels attached to this block. | [optional] [readonly]
**operator** | **string** | The action to perform. |
**program** | [**\TalonOne\Client\Model\UpdateTierBlock1Program**](UpdateTierBlock1Program.md) |  | [optional]
**subledger** | **string** | The name of the subledger to update the tier in, if subledgers are enabled for the loyalty program. Can be empty if this block boosts the tier in the loyalty program&#39;s main ledger instead of a subledger. |
**tier** | [**\TalonOne\Client\Model\TierBlockReference**](TierBlockReference.md) | The tier to update. |
**reason** | **string** | The reason for the tier update. |
**expiryDate** | **mixed** | Expiration date of the loyalty tier boost. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
