# RuleFailureReason

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaignID** | **int** | The ID of the campaign that contains the rule that failed. |
**campaignName** | **string** | The name of the campaign that contains the rule that failed. |
**rulesetID** | **int** | The ID of the ruleset that contains the rule that failed. |
**couponID** | **int** | The ID of the coupon that was being evaluated at the time of the rule failure. | [optional]
**couponValue** | **string** | The code of the coupon that was being evaluated at the time of the rule failure. | [optional]
**referralID** | **int** | The ID of the referral that was being evaluated at the time of the rule failure. | [optional]
**referralValue** | **string** | The code of the referral that was being evaluated at the time of the rule failure. | [optional]
**rewardId** | **int** | The ID of the reward that was being evaluated at the time of the rule failure. | [optional]
**rewardIntegrationId** | **string** | The integration ID of the reward that was being evaluated at the time of the rule failure. | [optional]
**ruleIndex** | **int** | The index of the rule that failed within the ruleset. |
**ruleName** | **string** | The name of the rule that failed within the ruleset. |
**conditionIndex** | **int** | The index of the condition that failed. | [optional]
**effectIndex** | **int** | The index of the effect that failed. | [optional]
**details** | **string** | More details about the failure. | [optional]
**evaluationGroupID** | **int** | The ID of the evaluation group. For more information, see [Managing campaign evaluation](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation). | [optional]
**evaluationGroupMode** | **string** | The evaluation mode of the evaluation group. For more information, see [Managing campaign evaluation](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation). | [optional]
**budgetAction** | **string** | The limitable action of the budget limit that was reached. For example: - &#x60;setDiscount&#x60; - &#x60;setDiscountEffect&#x60; - &#x60;createCoupon&#x60; - &#x60;redeemCoupon&#x60; - &#x60;createReferral&#x60; - &#x60;redeemReferral&#x60; - &#x60;createLoyaltyPoints&#x60; - &#x60;createLoyaltyPointsEffect&#x60; - &#x60;redeemLoyaltyPoints&#x60; - &#x60;redeemLoyaltyPointsEffect&#x60; - &#x60;awardGiveaway&#x60; - &#x60;customEffect&#x60; - &#x60;callApi&#x60; - &#x60;addFreeItemEffect&#x60; | [optional]
**budgetLimit** | **float** | The configured budget limit that was reached. | [optional]
**budgetCounter** | **float** | The value of the budget counter at the time the limit was reached. | [optional]
**budgetDelta** | **float** | The value that the budget counter was about to be increased by when the budget limit was reached. Adding this value to &#x60;budgetCounter&#x60; will exceed &#x60;budgetLimit&#x60;. | [optional]
**budgetEntities** | **string[]** | The entities that the reached budget limit applies to. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
