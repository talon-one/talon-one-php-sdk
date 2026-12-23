# ExperimentResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**variants** | [**\TalonOne\Client\Model\ExperimentVariantResult[]**](ExperimentVariantResult.md) |  |
**confidence** | [**\TalonOne\Client\Model\ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | **Deprecated.** Use the &#x60;confidence&#x60; property of each &#x60;ExperimentVariantResult&#x60; instead. Still returned for backwards compatibility, but only contains the confidence of the variant with &#x60;order: 1&#x60; relative to the baseline variant (&#x60;order: 0&#x60;). Confidence for any other variants is not included. |
**experimentId** | **int** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
