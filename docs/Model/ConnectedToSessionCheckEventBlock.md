# ConnectedToSessionCheckEventBlock

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for this block. | [optional] [readonly]
**type** | **string** | A block discriminator of type &#x60;checkEvent&#x60;. |
**tags** | **string[]** | Semantic labels attached to this block. | [optional] [readonly]
**operator** | **string** | The operator applied to the event. Must be &#x60;connectedToSession&#x60;. |
**eventType** | **string** | The event type to check against. Required for &#x60;ofType&#x60; and not allowed for &#x60;connectedToSession&#x60;. | [optional]
**matchers** | [**\TalonOne\Client\Model\Block[]**](Block.md) | Conditions on the event&#39;s attributes. All must pass. A bare &#x60;attribute&#x60; name refers to an event attribute. Not allowed for &#x60;connectedToSession&#x60;. In requests, each must be a &#x60;checkAttribute&#x60; block without &#x60;onFailure&#x60;. | [optional]
**onFailure** | [**\TalonOne\Client\Model\Block[]**](Block.md) | Promotion blocks evaluated when this block fails or returns false. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
