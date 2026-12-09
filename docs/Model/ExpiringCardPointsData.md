# ExpiringCardPointsData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expiryDate** | **\DateTime** | The expiration date of loyalty points. |
**loyaltyProgramID** | **int** | The ID of the loyalty program. |
**amountOfExpiringPoints** | **float** | The amount of loyalty points that will be expired soon. |
**subledgerID** | **string** | The ID of the subledger within the loyalty program where these points were added. |
**cardIdentifier** | **string** | The identifier of the loyalty card, &#x60;which must match the regular expression &#x60;^[A-Za-z0-9._%+@-]+$&#x60;. |
**usersPerCardLimit** | **int** | The maximum number of customer profiles with which a card can be shared. This can be set to &#x60;0&#x60; for no limit. |
**profiles** | **string[]** | The integration IDs of the customer profiles linked to the card. |
**created** | **\DateTime** | The timestamp when the loyalty transaction occurred. | [optional]
**awaitsActivation** | **bool** | Indicates whether the points have an action-based start date. This property is returned only for point transactions with an action-based start date. | [optional]
**validityDuration** | **string** | The duration for which the points remain active, relative to the activation date.  **Note**: This only applies to points for which &#x60;AwaitsActivation&#x60; is &#x60;true&#x60; and &#x60;ExpiryDate&#x60; is not set. | [optional]
**transactionUUID** | **string** | The identifier of the points addition transaction in the loyalty ledger  that the expiring points come from. Each entry in &#x60;Data&#x60; refers to the  points of one addition transaction.  You can use this property to match the expiring points with deductions  in the loyalty ledger. This shows whether the points expired unused or  were redeemed before they expired. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
