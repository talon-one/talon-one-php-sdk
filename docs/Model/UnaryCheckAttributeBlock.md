# UnaryCheckAttributeBlock

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier for this block. | [optional] [readonly]
**type** | **string** | A block discriminator of type &#x60;checkAttribute&#x60;. |
**tags** | **string[]** | Semantic labels attached to this block. | [optional] [readonly]
**operator** | **string** | The unary operator applied to the attribute. These operators require no comparison value. |
**attribute** | **mixed** | The attribute path identifier (e.g. \&quot;$Session.Total\&quot;), or a &#x60;MaskedTime&#x60; object for a day-of-week check. |
**value** | **mixed** | The comparison value for scalar operators. To compare only some parts of a time, use a &#x60;MaskedTime&#x60; object with &#x60;equals&#x60; or &#x60;not(equals)&#x60;, or a list of them with &#x60;oneOf&#x60; or &#x60;not(oneOf)&#x60;. With &#x60;equals&#x60; or &#x60;not(equals)&#x60;, an RFC3339 timestamp matches on the date only. | [optional]
**min** | **mixed** | The minimum value allowed for the &#x60;between&#x60; operator. | [optional]
**max** | **mixed** | The maximum value allowed for the &#x60;between&#x60; operator. | [optional]
**start** | [**\TalonOne\Client\Model\CheckAttributeBlockBase1Start**](CheckAttributeBlockBase1Start.md) |  | [optional]
**end** | [**\TalonOne\Client\Model\CheckAttributeBlockBase1End**](CheckAttributeBlockBase1End.md) |  | [optional]
**startInclusive** | **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;start&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional]
**endInclusive** | **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;end&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional]
**timezoneInsensitive** | **bool** | Whether to compare times without converting them to the time zone of the Application. Applies to &#x60;equals&#x60; and &#x60;not(equals)&#x60; with a &#x60;MaskedTime&#x60; object (default &#x60;false&#x60;) or an RFC3339 timestamp (default &#x60;true&#x60;). &#x60;oneOf&#x60; and &#x60;not(oneOf)&#x60; with a list of &#x60;MaskedTime&#x60; objects ignore this property and do not convert time zones. Must be &#x60;false&#x60; or omitted for &#x60;within&#x60; and &#x60;not(within)&#x60;. | [optional]
**values** | **mixed** | The set of values to match against for list operators. For location operators (&#x60;in&#x60;, &#x60;not(in)&#x60;), an array of objects with a &#x60;geometry&#x60; (see &#x60;GeoJSONGeometry&#x60;) and an optional &#x60;name&#x60;, or a string reference to a list attribute. For &#x60;oneOf&#x60; and &#x60;not(oneOf)&#x60;, a list of &#x60;MaskedTime&#x60; objects with the same components. | [optional]
**count** | **mixed** | The count threshold for &#x60;containsAtLeast&#x60; and &#x60;containsExactly&#x60; operators. | [optional]
**onFailure** | [**\TalonOne\Client\Model\Block[]**](Block.md) | Promotion blocks evaluated when this block fails or returns false. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
