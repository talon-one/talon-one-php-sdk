# DigitalPassTemplate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**templateId** | **string** | The ID of the digital pass template. |
**loyaltyProgramId** | **int** | The ID of the loyalty program the digital pass template belongs to. |
**name** | **string** | The name of the digital pass template. |
**platform** | **string** | The wallet platform of the digital pass template. |
**status** | **string** | The status of the digital pass template.  An archived template cannot be used to generate new digital passes. |
**body** | **array<string,mixed>** | The digital pass template configuration, including its version, variables, assets, and platform-specific payload. |
**createdAt** | **\DateTime** | The date and time the digital pass template was created. |
**updatedAt** | **\DateTime** | The date and time the digital pass template was last updated. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
