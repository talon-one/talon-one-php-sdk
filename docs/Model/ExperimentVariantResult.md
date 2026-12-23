# ExperimentVariantResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**variantId** | **int** | The ID of the variant. | [optional]
**variantName** | **string** | The name of the variant. | [optional]
**variantWeight** | **int** | The weight of the variant. | [optional]
**order** | **int** | The position of this variant in the experiment. The variant with &#x60;order: 0&#x60; is the baseline (primary) variant. | [optional]
**isWinner** | **bool** | Calculated flag if the variant is the winner. | [optional]
**confidence** | [**\TalonOne\Client\Model\ExperimentVariantResultConfidence**](ExperimentVariantResultConfidence.md) | The statistical confidence of this variant&#39;s performance relative to the baseline variant (&#x60;order: 0&#x60;). Absent for the baseline variant itself. | [optional]
**totalRevenue** | **float** | The total, pre-discount value of all items purchased in a customer session. | [optional]
**sessionsCount** | **float** | The number of all closed sessions. | [optional]
**avgItemsPerSession** | **float** | The number of items from sessions divided by the number of sessions. | [optional]
**avgSessionValue** | **float** | The gross average order value (AOV), calculated by dividing the revenue value by the number of sessions. | [optional]
**avgDiscountedSessionValue** | **float** | The net average order value (AOV), calculated by dividing the discounted revenue value by the number of sessions. | [optional]
**totalDiscounts** | **float** | The total value of discounts given for cart items in sessions. | [optional]
**couponsCount** | **float** | The number of times a coupon was successfully redeemed in sessions. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
