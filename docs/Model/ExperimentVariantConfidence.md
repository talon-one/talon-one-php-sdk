# ExperimentVariantConfidence

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**variantId** | **int** | The ID of the variant. |
**order** | **int** | The position of this variant in the experiment. Always ≥ 1 since the baseline variant (&#x60;order: 0&#x60;) is excluded from this array. |
**confidence** | [**\TalonOne\Client\Model\ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | The statistical confidence of this variant&#39;s performance relative to the baseline variant (&#x60;order: 0&#x60;). |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
