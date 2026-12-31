# IntegrationHubMarketplaceConnection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | The key of the connection type. |
**label** | **string** | The label of the connection type. |
**oauth2Type** | **string** | The OAuth 2.0 grant type. Absent for connections that do not use OAuth 2.0. | [optional]
**inputs** | [**\TalonOne\Client\Model\IntegrationHubMarketplaceConnectionInput[]**](IntegrationHubMarketplaceConnectionInput.md) | The inputs that the user fills in for the connection. |
**scopedConfigVariableId** | **string** | The ID of the customer connection type. Set when the configuration variable takes a customer connection, which the customer creates once and links to any number of instances with &#x60;customerConnectionId&#x60;. | [optional]
**scope** | **string** | The scope of a customer connection type, for example &#x60;CUSTOMER&#x60;. | [optional]
**managedBy** | **string** | Who manages the connections of a customer connection type, for example &#x60;CUSTOMER&#x60; or &#x60;ORG&#x60;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
