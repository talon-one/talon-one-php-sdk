# LimitCounter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaignId** | **int** | The ID of the campaign that owns this entity. |
**applicationId** | **int** | The ID of the Application that owns this entity. |
**accountId** | **int** | The ID of the account that owns this entity. |
**id** | **int** | Unique ID for this entity. |
**action** | **string** | The limitable action of the limit counter. For example: - &#x60;setDiscount&#x60; - &#x60;setDiscountEffect&#x60; - &#x60;createCoupon&#x60; - &#x60;redeemCoupon&#x60; - &#x60;createReferral&#x60; - &#x60;redeemReferral&#x60; - &#x60;createLoyaltyPoints&#x60; - &#x60;createLoyaltyPointsEffect&#x60; - &#x60;redeemLoyaltyPoints&#x60; - &#x60;redeemLoyaltyPointsEffect&#x60; - &#x60;awardGiveaway&#x60; - &#x60;customEffect&#x60; - &#x60;callApi&#x60; - &#x60;addFreeItemEffect&#x60; |
**profileId** | **int** | The profile ID for which this limit counter is used. | [optional]
**profileIntegrationId** | **string** | The profile integration ID for which this limit counter is used. | [optional]
**couponId** | **int** | The internal coupon ID for which this limit counter is used. | [optional]
**couponValue** | **string** | The coupon value for which this limit counter is used. | [optional]
**referralId** | **int** | The referral ID for which this limit counter is used. | [optional]
**referralValue** | **string** | The referral value for which this limit counter is used. | [optional]
**identifier** | **string** | The arbitrary identifier for which this limit counter is used. | [optional]
**period** | **string** | The time period for which this limit counter is used. | [optional]
**limit** | **float** | The highest possible value for this limit counter. |
**counter** | **float** | The current value for this limit counter. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
