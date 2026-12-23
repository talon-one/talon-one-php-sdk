# IntegrationHubExpiringPointsJobParams

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**loyaltyProgramId** | **int** | The ID of the loyalty program the job runs for. |
**subledgerId** | **string** | The ID of the subledger the job runs for. When not set, the job runs for all subledgers. An empty string selects the main ledger. | [optional]
**minimumPoints** | **float** | Only ledger entries with more than this number of points are included. Defaults to 0. | [optional] [default to 0]
**after** | **\DateTime** | The exclusive lower bound of the event window. |
**before** | **\DateTime** | The inclusive upper bound of the event window. Must be later than &#x60;after&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
