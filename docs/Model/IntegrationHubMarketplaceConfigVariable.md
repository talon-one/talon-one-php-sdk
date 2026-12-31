# IntegrationHubMarketplaceConfigVariable

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The ID of the instance configuration variable. |
**key** | **string** | The key of the configuration variable, used by page elements and when saving values. |
**dataType** | **string** | The data type of the configuration variable, for example &#x60;STRING&#x60;, &#x60;BOOLEAN&#x60;, &#x60;PICKLIST&#x60; or &#x60;CONNECTION&#x60;. |
**description** | **string** | The help text of the configuration variable. | [optional]
**header** | **string** | The heading shown above the configuration variable. | [optional]
**defaultValue** | **string** | The default value of the configuration variable. | [optional]
**collectionType** | **string** | The collection type of the configuration variable, if it holds several values. | [optional]
**orgOnly** | **bool** | Indicates whether only the organization can set the configuration variable. | [optional]
**pickList** | **string[]** | The allowed values of a &#x60;PICKLIST&#x60; configuration variable. | [optional]
**meta** | **mixed** | Additional display settings of the configuration variable, as defined in the Integration Hub. | [optional]
**value** | **string** | The current value of the configuration variable. | [optional]
**status** | **string** | The status of a &#x60;CONNECTION&#x60; configuration variable, for example &#x60;PENDING&#x60; or &#x60;ACTIVE&#x60;. | [optional]
**authorizeUrl** | **string** | The URL to open to authorize an OAuth 2.0 connection. | [optional]
**inputs** | [**\TalonOne\Client\Model\IntegrationHubMarketplaceInput[]**](IntegrationHubMarketplaceInput.md) | The current values of the inputs of a &#x60;CONNECTION&#x60; configuration variable. | [optional]
**connection** | [**\TalonOne\Client\Model\IntegrationHubMarketplaceConnection**](IntegrationHubMarketplaceConnection.md) |  | [optional]
**customerConnectionId** | **string** | The ID of the customer connection linked to the configuration variable. | [optional]
**dataSourceId** | **string** | The ID of the data source that provides the options of the configuration variable. | [optional]
**dataSourceType** | **string** | The type of content that the data source returns, for example &#x60;picklist&#x60; or &#x60;jsonForm&#x60;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
