# CustomerProfileIntegrationRequestV2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attributes** | **array<string,mixed>** | Arbitrary properties associated with this item. | [optional]
**evaluableCampaignIds** | **int[]** | When using the &#x60;dry&#x60; query parameter, use this property to list the campaign to be evaluated by the Rule Engine.  These campaigns will be evaluated, even if they are disabled, allowing you to test specific campaigns before activating them. | [optional]
**responseContent** | **string[]** | Extends the response with the chosen data entities. Use this property to get as much data back as needed from one request instead of sending extra requests to other endpoints. | [optional]
**audiencesChanges** | [**\TalonOne\Client\Model\ProfileAudiencesChanges**](ProfileAudiencesChanges.md) | Audiences memberships changes for this profile. | [optional]
**loyaltyCards** | **string[]** | The identifier of the loyalty card linked to this customer profile. You  can provide only one loyalty card.  **Note**: This property is allowed only when the &#x60;runRuleEngine&#x60; query  parameter is &#x60;true&#x60;. Otherwise, the request fails with a &#x60;400&#x60; error. | [optional]
**rewardIntegrationIds** | **string[]** | The integration IDs of the unlocked rewards that can be used in this request. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
