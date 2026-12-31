# NewDigitalPassTemplate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | The name of the digital pass template. |
**platform** | **string** | The wallet platform of the digital pass template. |
**body** | **array<string,mixed>** | The digital pass template configuration containing the following required properties:  - &#x60;version&#x60;: The template format version. Currently only &#x60;1&#x60; is supported. - &#x60;variables&#x60;: The dynamic variables used in the template. - &#x60;assets&#x60;: The named static assets available to the template. - &#x60;payload&#x60;: The platform-specific pass configuration. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
