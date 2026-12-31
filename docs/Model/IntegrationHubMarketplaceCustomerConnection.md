# IntegrationHubMarketplaceCustomerConnection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The ID of the customer connection. |
**name** | **string** | The name of the customer connection. |
**scopedConfigVariableId** | **string** | The ID of the customer connection type. |
**scopedConfigVariableKey** | **string** | The name of the customer connection type. | [optional]
**status** | **string** | The status of an OAuth 2.0 connection, for example &#x60;PENDING&#x60; or &#x60;ACTIVE&#x60;. | [optional]
**authorizeUrl** | **string** | The URL to open to authorize an OAuth 2.0 connection. | [optional]
**inputs** | [**\TalonOne\Client\Model\IntegrationHubMarketplaceInput[]**](IntegrationHubMarketplaceInput.md) | The current values of the inputs of the connection. Secret values are never returned. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
