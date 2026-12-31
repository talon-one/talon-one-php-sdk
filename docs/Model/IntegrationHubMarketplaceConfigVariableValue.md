# IntegrationHubMarketplaceConfigVariableValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | The key of the configuration variable. |
**value** | **string** | The value of a configuration variable that is not a &#x60;CONNECTION&#x60;. | [optional]
**connectionInputs** | [**\TalonOne\Client\Model\IntegrationHubMarketplaceInput[]**](IntegrationHubMarketplaceInput.md) | The input values of a &#x60;CONNECTION&#x60; configuration variable. Omit an input to keep its stored value. | [optional]
**customerConnectionId** | **string** | The ID of the customer connection to link to a &#x60;CONNECTION&#x60; configuration variable whose connection has a &#x60;scopedConfigVariableId&#x60;. Takes precedence over &#x60;connectionInputs&#x60; and &#x60;value&#x60;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
