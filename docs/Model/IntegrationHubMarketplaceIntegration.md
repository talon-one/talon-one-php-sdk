# IntegrationHubMarketplaceIntegration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The ID of the latest marketplace version of the integration in the Integration Hub. |
**name** | **string** | The name of the integration. |
**description** | **string** | The description of the integration shown in the marketplace. |
**category** | **string** | The marketplace category of the integration. |
**avatarUrl** | **string** | The relative URL of the integration&#39;s avatar in the Integration Hub. | [optional]
**allowMultipleInstances** | **bool** | Indicates whether the integration can be activated more than once. |
**versionSequenceId** | **string** | The identifier shared by all versions of the integration. |
**instances** | [**\TalonOne\Client\Model\IntegrationHubMarketplaceInstance[]**](IntegrationHubMarketplaceInstance.md) | The instances of this integration that exist for the current deployment. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
