# ExperimentConfidenceTimelineDataPoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **\DateTime** | The date-time this data point represents. |
**confidence** | [**\TalonOne\Client\Model\ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | **Deprecated.** Use &#x60;variantConfidences&#x60; instead. Still returned for backwards compatibility, but only covers the baseline variant and the first test variant. Confidence for any other variants is not included. |
**variantConfidences** | [**\TalonOne\Client\Model\ExperimentVariantConfidence[]**](ExperimentVariantConfidence.md) | Per-variant confidence relative to the baseline variant (&#x60;order: 0&#x60;), with one entry per test variant. Empty until there is sufficient data for all test variants. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
