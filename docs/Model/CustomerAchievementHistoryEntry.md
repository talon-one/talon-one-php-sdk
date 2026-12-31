# CustomerAchievementHistoryEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** | The status of the customer&#39;s progress in the achievement:  - &#x60;inprogress&#x60;: The customer has started the achievement and has not yet   reached the target. - &#x60;completed&#x60;: The customer has reached the target. - &#x60;expired&#x60;: The period ended before the customer reached the target. - &#x60;not_started&#x60;: The customer has not started the achievement yet, or the previous period of a recurring achievement has ended and they have not made progress in the new period yet. |
**progress** | **float** | The current progress of the customer in the achievement. |
**startDate** | **\DateTime** | Timestamp at which the customer started the achievement. | [optional]
**completionDate** | **\DateTime** | Timestamp at which point the customer completed the achievement. | [optional]
**endDate** | **\DateTime** | Timestamp at which point the achievement ends and resets for the customer. | [optional]
**progressTrackerId** | **int** | The ID of the customer&#39;s progress tracker for this achievement. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
