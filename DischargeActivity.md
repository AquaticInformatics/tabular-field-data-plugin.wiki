# DischargeActivity Details

The DischargeActivity definition derives from the [TimeRangeActivity](./TimeRangeActivity) definition, and includes all of the base class properties.

| PropertyName | Required | Description |
|---|---|---|
| TotalDischarge | Y | |
| ChannelName | N | |
| Party | N | |
| MeasurementId | N | |
| DischargeUnitId | N | |
| AreaUnitId | N | |
| AreaValue | N | |
| DistanceUnitId | N | |
| WidthValue | N | |
| VelocityUnitId | N | |
| MeanIndexVelocity | N | |
| ShowInDataCorrection | N | |
| ShowInRatingDevelopment | N | |
| PreventAutomaticPublishing | N | |
| AdjustmentType | N | If set, must be one of: <br/> - `Percentage` <br/> - `Amount` |
| AdjustmentAmount | N | |
| ReasonForAdjustment | N | If set, must be one of: <br/> - `Unspecified` <br/> - `Measured` <br/> - `AdjustedForStorage` <br/> - `AdjustedForOtherFlows` <br/> - `MainChannelFlowOnly` <br/> - `AdjustedForTidalEffect` <br/> - `AdjustedForOtherFactors` |
| GradeCode | N | |
| GradeName | N | |
| UncertaintyType | N | If set, must be one of: <br/> - `None` <br/> - `Quantitative` <br/> - `Qualitative` |
| QualityAssuranceComments | N | |
| QuantitativeUncertainty | N | |
| QualitativeUncertainty | N | |
| MeanGageHeightDurationHours | N | |
| ManuallyCalculatedMeanGageHeight | N | |
| MeanGageHeightDifferenceDuringVisit | N | |
| [`[GageHeightMeasurement]`](../GageHeightMeasurements)<br/>[`[[GageHeightMeasurements]]`](../GageHeightMeasurements) | N | A list of gage height measurements for the discharge activity. |

